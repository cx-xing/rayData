# M13 · AI 增强功能

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P1 / Phase 6 AI 增强 |
| 预估人天 | 5 |
| 前置依赖 | M05, M11 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现两个 AI 增强能力以降低工业用户使用门槛：（1）场景布局智能生成——3D 编辑器内上传设备清单（CSV/Excel），后端调用外部大模型 API（GLM/Qwen）按设备类型和层级关系生成 3D 场景模型节点树（匹配模型 URL/摆放位置/旋转角度），用户预览后一键应用；（2）数据绑定智能推荐——大屏编辑器内选择数据源后，AI 根据组件类型和数据字段语义推荐 3 个字段→属性映射方案（含转换规则+置信度），一键应用。对应 PRD AI 增强 1（场景布局智能生成）+ AI 增强 2（数据绑定智能推荐）。

## 2. 前置依赖

- **模块依赖**：
  - M05（3D 场景导出与模型库）已完成：提供 3D 模型库（设备类型 → 模型 URL 映射）、`SceneLoader.ImportMesh` 加载能力
  - M11（数据源与数据绑定）已完成：提供数据源字段列表、`FieldMapper`/`TransformRule` 映射体系（AI 推荐结果需转换为 `FieldMappingConfig`）
- **基础设施依赖**：
  - 外部大模型 API（GLM/Qwen）可访问，API key 就绪
  - 后端 AI 服务模块就绪
- **技术基线依赖**（见总纲第 2 节）：
  - Spring Boot 2.7.x（后端 AI 服务封装）
  - 外部大模型 API（GLM/Qwen）
  - Babylon.js 7.x（前端场景节点生成）、Pinia 2.1.x、Element Plus 2.7.x
- **全局规范依赖**：见总纲第 4 节（API 规范、错误码体系 60001/60002、安全规范-API key 加密、日志规范-脱敏）

## 3. 现状

### 3.1 现有代码摸底（依赖模块已实现）

- **3D 模型库**（M05）：
  - 文件路径：`src/renderer/scene/library/ModelLibrary.ts`
  - 类名：`ModelLibrary`
  - 关键方法：`getModelByType(deviceType: string) → ModelAsset | null`、`addModelToScene(modelAsset, position, rotation) → TransformNode`
  - 当前行为：按设备类型（泵/阀/电机/储罐/管道）映射到 glTF 模型 URL，支持拖拽添加到场景
  - 可复用：是（AI 布局生成结果调用 `addModelToScene` 落地）

- **数据源字段**（M11）：
  - 类名：`DataSourceTester`、`useDataSourceStore`
  - 关键方法：`test(config) → { fields: [{name, type, sampleValue}] }`
  - 当前行为：测试连接返回字段列表（名称/类型/采样值）
  - 可复用：是（AI 绑定推荐输入）

- **字段映射配置**（M11）：
  - 类名：`FieldMapper`、`TransformRule`（LinearMapRule/ThresholdRule/EnumMapRule）
  - 当前行为：手动配置字段映射
  - 可复用：是（AI 推荐结果转换为 `FieldMappingConfig` 应用）

### 3.2 参考实现（新建部分）

- **大模型 API 客户端**：后端封装 `LLMClient`，支持 GLM/Qwen，HTTP 调用，超时控制
- **提示词工程**：后端维护提示词模板，按设备类型/层级关系（布局）或组件类型/字段语义（绑定）动态填充
- **降级方案**：AI 调用失败/超时，布局用占位立方体、绑定返回手动配置提示

## 4. 改造点

### 4.1 数据模型变更

无（AI 调用无状态，结果直接返回前端应用；如需缓存可后续扩展 `ray_ai_cache` 表，V1.0 不做）。

### 4.2 API 设计

#### POST /api/v1/ai/scene-layout（场景布局生成）

**描述**：接收设备清单，调用大模型生成 3D 场景布局方案

**认证**：Bearer Token（JWT）

**请求体**（multipart/form-data 或 JSON）：
```json
{
  "devices": [
    { "name": "1号水泵", "type": "泵", "count": 1, "area": "A区", "parent": "" },
    { "name": "进水阀门", "type": "阀门", "count": 2, "area": "A区", "parent": "1号水泵" }
  ],
  "sceneParams": { "factorySize": { "length": 50, "width": 30 }, "gridDensity": 5 }
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| devices | array | 是 | 1-200 条 | 设备清单 |
| devices[].name | string | 是 | 1-50 字符 | 设备名称 |
| devices[].type | string | 是 | 泵/阀门/电机/储罐/管道/换热器/风机 | 设备类型 |
| devices[].count | number | 是 | 1-100 | 数量 |
| devices[].area | string | 否 | 1-50 字符 | 所属区域 |
| devices[].parent | string | 否 | 1-50 字符 | 上级设备名称 |
| sceneParams | object | 否 | - | 场景参数 |
| sceneParams.factorySize | object | 否 | length/width > 0 | 厂房尺寸（米） |
| sceneParams.gridDensity | number | 否 | 1-20 | 网格密度 |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "layout": [
      {
        "deviceName": "1号水泵",
        "deviceType": "泵",
        "modelUrl": "https://minio.xxx/raydata/models/pump.glb",
        "position": { "x": 5, "y": 0, "z": 5 },
        "rotation": { "x": 0, "y": 0, "z": 0 },
        "scale": { "x": 1, "y": 1, "z": 1 },
        "confidence": 0.95,
        "note": ""
      },
      {
        "deviceName": "未识别设备",
        "deviceType": "未知",
        "modelUrl": "https://minio.xxx/raydata/models/placeholder-cube.glb",
        "position": { "x": 10, "y": 0, "z": 5 },
        "rotation": { "x": 0, "y": 0, "z": 0 },
        "scale": { "x": 1, "y": 1, "z": 1 },
        "confidence": 0.3,
        "note": "未匹配模型，已用占位立方体代替"
      }
    ],
    "generatedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数校验失败（设备清单为空/超限） |
| 401 | 10001 | 未认证 |
| 504 | 60001 | AI 调用失败 |
| 504 | 60002 | AI 超时 |

#### POST /api/v1/ai/binding-recommend（数据绑定推荐）

**描述**：接收组件信息 + 数据源字段，调用大模型返回映射方案列表

**认证**：Bearer Token（JWT）

**请求体**：
```json
{
  "component": {
    "type": "3d-model",
    "subtype": "电机",
    "nodeId": "motor-001",
    "supportedProperties": ["rotationSpeed", "emissiveColor", "emissiveIntensity", "visible"]
  },
  "dataSourceFields": [
    { "name": "转速", "type": "number", "sampleValue": 1500, "range": [0, 3000] },
    { "name": "温度", "type": "number", "sampleValue": 65, "range": [20, 90] },
    { "name": "状态", "type": "enum", "sampleValue": "运行", "enumValues": ["运行", "停机", "故障"] }
  ]
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| component | object | 是 | - | 组件信息 |
| component.type | string | 是 | 2d-chart/3d-model | 组件类型 |
| component.subtype | string | 是 | 电机/泵/柱状图/仪表盘 等 | 组件子类型 |
| component.nodeId | string | 3d-model 必填 | - | 3D 节点 ID |
| component.supportedProperties | array | 是 | - | 组件支持的属性列表 |
| dataSourceFields | array | 是 | 1-50 条 | 数据源字段列表 |
| dataSourceFields[].name | string | 是 | 1-50 字符 | 字段名称 |
| dataSourceFields[].type | string | 是 | number/string/enum | 数据类型 |
| dataSourceFields[].sampleValue | any | 是 | - | 采样值 |
| dataSourceFields[].range | array | 否 | [min, max] | 数值范围（type=number） |
| dataSourceFields[].enumValues | array | 否 | - | 枚举值（type=enum） |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "recommendations": [
      {
        "confidence": 0.95,
        "mappings": [
          { "field": "转速", "targetProperty": "rotationSpeed", "transformRule": { "type": "linearMap", "inputRange": [0, 3000], "outputRange": [0, 2] } },
          { "field": "温度", "targetProperty": "emissiveColor", "transformRule": { "type": "threshold", "ranges": [{ "min": 0, "max": 60, "output": "blue" }, { "min": 60, "max": 80, "output": "yellow" }, { "min": 80, "max": 200, "output": "red" }] } },
          { "field": "状态", "targetProperty": "visible", "transformRule": { "type": "enumMap", "mapping": { "运行": true, "停机": false, "故障": true } } }
        ],
        "description": "转速驱动旋转，温度阈值变色，状态控制显隐"
      },
      {
        "confidence": 0.80,
        "mappings": [ { "field": "转速", "targetProperty": "rotationSpeed", "transformRule": { "type": "linearMap", "inputRange": [0, 3000], "outputRange": [0, 2] } } ],
        "description": "仅转速映射，其余手动配置"
      },
      {
        "confidence": 0.60,
        "mappings": [ { "field": "转速", "targetProperty": "labelText", "transformRule": { "type": "none" } } ],
        "description": "全部映射到 POI 标签文本展示"
      }
    ],
    "generatedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数校验失败 |
| 401 | 10001 | 未认证 |
| 504 | 60001 | AI 调用失败 |
| 504 | 60002 | AI 超时 |

### 4.3 核心类/组件设计

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| `AiController` | Controller | AI 接口入口（scene-layout / binding-recommend） |
| `AiService` | Service | AI 服务封装：调用 LLM、超时控制、降级处理、结果解析 |
| `SceneLayoutPromptBuilder` | Service | 场景布局提示词构建：按设备类型/层级关系/区域分组生成提示词 |
| `BindingRecommendPromptBuilder` | Service | 绑定推荐提示词构建：按组件类型/字段语义生成提示词 |
| `LLMClient` | Service | 大模型 API 客户端：支持 GLM/Qwen，HTTP 调用，超时 30s，重试 1 次 |
| `LayoutResultParser` | Service | 布局结果解析：LLM 返回 JSON 解析为布局方案，模型 URL 匹配 |
| `BindingResultParser` | Service | 绑定结果解析：LLM 返回 JSON 解析为映射方案列表 |
| `ModelUrlResolver` | Service | 设备类型 → 模型 URL 解析（复用 M05 模型库映射，未匹配返回占位立方体 URL） |

**前端**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| `SceneLayoutGenerator` | Service + UI | 场景布局生成：上传 CSV/Excel → 调用 scene-layout 接口 → 预览布局 → 一键应用 | `generate(devices) → Promise<Layout>`、`applyLayout(layout) → void` |
| `BindingRecommender` | Service + UI | 绑定推荐：选择数据源 → 调用 binding-recommend 接口 → 展示 3 方案 → 一键应用 | `recommend(component, fields) → Promise<Recommendation[]>`、`applyRecommendation(rec) → void` |
| `LayoutPreviewPanel` | Component | 布局预览面板：3D 场景预览生成的节点树，置信度提示，应用/重新生成按钮 | 展示型组件 |
| `RecommendationListPanel` | Component | 推荐方案列表：3 个方案卡片（置信度+映射详情），一键应用按钮 | 展示型组件 |

### 4.4 配置变更

```yaml
# application.yml 新增配置
raydata:
  ai:
    enabled: true                          # AI 功能总开关
    provider: glm                          # glm / qwen
    glm:
      api-key: ${GLM_API_KEY:}             # 从环境变量读取，不硬编码
      api-url: https://open.bigmodel.cn/api/paas/v4/chat/completions
      model: glm-4
      timeout: 30000                       # 超时 ms
      retry: 1                             # 重试次数
    qwen:
      api-key: ${QWEN_API_KEY:}
      api-url: https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation
      model: qwen-max
      timeout: 30000
      retry: 1
    fallback:
      layout-placeholder-model: https://minio.xxx/raydata/models/placeholder-cube.glb
      binding-manual-hint: true            # 绑定失败时提示手动配置
```

### 4.5 依赖变更

```xml
<!-- 后端：HTTP 客户端调用大模型 API（Spring Boot 已含 RestTemplate/WebClient，无需新增） -->
<!-- 如使用 OkHttp 可选 -->
```

```json
// 前端：无新增（使用现有 axios + Element Plus + Babylon.js）
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。

- [ ] 1. `application.yml` AI 配置编写 + 验证：api-key 从环境变量读取（不硬编码）、provider/model/timeout/retry 配置
- [ ] 2. 后端 `LLMClient` 实现 + 单元测试：GLM/Qwen HTTP 调用、超时 30s、重试 1 次、响应 JSON 解析、API key 日志脱敏
- [ ] 3. 后端 `SceneLayoutPromptBuilder` 实现 + 单元测试：按设备类型/层级关系/区域分组生成提示词，约束 LLM 输出 JSON Schema
- [ ] 4. 后端 `BindingRecommendPromptBuilder` 实现 + 单元测试：按组件类型/字段语义生成提示词，约束 LLM 输出映射方案 JSON
- [ ] 5. 后端 `LayoutResultParser` 实现 + 单元测试：解析 LLM 返回 JSON 为布局方案，`ModelUrlResolver` 匹配模型 URL（未匹配用占位立方体）
- [ ] 6. 后端 `BindingResultParser` 实现 + 单元测试：解析 LLM 返回为 3 个映射方案（含转换规则），校验字段/属性合法性
- [ ] 7. 后端 `AiService` 实现 + 单元测试：调用 LLMClient + PromptBuilder + Parser，超时/失败降级（布局返回占位立方体方案、绑定返回空列表+手动提示）
- [ ] 8. 后端 `AiController` 实现 + 接口测试（curl/Postman）：scene-layout / binding-recommend，校验错误码（60001/60002/40001）
- [ ] 9. 后端 `ModelUrlResolver` 实现 + 单元测试：设备类型 → 模型库 URL 映射（复用 M05），未匹配类型返回占位立方体 URL + note
- [ ] 10. 前端 `SceneLayoutGenerator` UI 实现 + 验证：3D 编辑器模型库面板「AI 生成布局」按钮，CSV/Excel 上传 + 解析为设备清单，调用接口，loading 态
- [ ] 11. 前端 `LayoutPreviewPanel` 实现 + 验证：3D 场景预览生成的节点树，置信度低的标注"未匹配模型，已用占位立方体代替"，应用/重新生成按钮
- [ ] 12. 前端 `SceneLayoutGenerator.applyLayout` 实现 + 验证：调用 M05 `ModelLibrary.addModelToScene` 按 position/rotation/scale 落地节点
- [ ] 13. 前端 `BindingRecommender` UI 实现 + 验证：大屏属性面板「数据绑定」选数据源后「AI 推荐映射」按钮，调用接口，loading 态
- [ ] 14. 前端 `RecommendationListPanel` 实现 + 验证：3 个方案卡片（置信度+映射详情+转换规则），一键应用按钮
- [ ] 15. 前端 `BindingRecommender.applyRecommendation` 实现 + 验证：将推荐方案转换为 M11 `FieldMappingConfig`（字段→属性+TransformRule），填充到数据绑定表单
- [ ] 16. 异常处理验证：
  - AI 调用失败：布局返回占位立方体方案、绑定 Toast 提示"AI 推荐失败，请手动配置"
  - AI 超时：返回 60002，前端 Toast"AI 响应超时，请重试"
  - LLM 返回非法 JSON：Parser 降级处理，不抛异常给前端
- [ ] 17. 集成测试 + 端到端验证：
  - 上传设备清单 CSV → 生成布局 → 预览 → 应用 → 3D 场景新增模型节点（含占位立方体）
  - 选组件 + 数据源 → AI 推荐 → 3 方案展示 → 一键应用 → 数据绑定表单填充 → 数据驱动生效
  - AI 超时降级验证
- [ ] 18. 回归验证：M05 模型库正常、M11 数据绑定正常（手动配置不受影响）、3D 编辑器/大屏编辑器其他功能不破坏
- [ ] 19. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] AI 增强 1（场景布局生成）：
  - 触发：3D 编辑器模型库面板「AI 生成布局」按钮，上传 CSV/Excel
  - 输入：设备清单（名称/类型/数量/区域/上级）+ 场景参数（厂房尺寸/网格密度）
  - 输出：3D 场景模型节点树（匹配模型 URL/摆放位置/旋转角度）+ 置信度提示
  - 未匹配类型用占位立方体 + 标注
  - 预览后一键应用
- [ ] AI 增强 2（数据绑定推荐）：
  - 触发：大屏属性面板「数据绑定」选数据源后「AI 推荐映射」
  - 输入：组件信息（类型/子类型/支持属性）+ 数据源字段（名称/采样值/类型）
  - 输出：3 个推荐方案（字段→属性映射+转换规则+置信度）
  - 一键应用填充到数据绑定表单
- [ ] 后端调用外部大模型 API（GLM/Qwen），提示词工程按设备类型/层级关系和组件类型/字段语义生成
- [ ] API 接口符合设计（scene-layout / binding-recommend，错误码 60001/60002/40001）
- [ ] 异常处理：AI 调用失败/超时返回降级方案（布局占位立方体、绑定手动配置提示）
- [ ] API key 从环境变量读取，不硬编码，日志脱敏
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过（布局生成 + 绑定推荐端到端验证）
- [ ] 回归验证通过（M05/M11 功能不破坏）
- [ ] 代码符合项目规范（命名、风格、安全：API key 加密、超时控制、降级）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 大模型 API 响应慢/超时 | 高 | 超时 30s + 重试 1 次；超时返回 60002；前端 Toast 提示重试；降级方案（布局占位立方体、绑定为空） |
| 大模型返回非法 JSON（格式漂移） | 高 | `LayoutResultParser`/`BindingResultParser` 容错解析，正则提取 JSON 块，解析失败降级返回空方案 + 错误日志 |
| 提示词注入（用户输入恶意内容） | 中 | 设备名称/字段名称做长度限制（≤50 字符）+ 特殊字符过滤，提示词模板隔离用户输入 |
| API key 泄露 | 高 | 从环境变量读取，不硬编码不进 git；日志脱敏；后端代理调用（前端不接触 key） |
| 大模型幻觉（生成不存在的模型 URL） | 中 | `ModelUrlResolver` 校验模型 URL 在模型库白名单内，不在则替换为占位立方体 |
| 布局生成结果位置重叠/不合理 | 中 | 提示词约束工业常识间距（如设备间距 ≥1m），前端预览供用户确认，可重新生成 |
| 大模型 API 费用/限流 | 中 | 后端可加 Redis 限流（同用户 10 次/分钟），超限返回 429；私有化部署由客户自行承担 API 费用 |
| GLM/Qwen 切换兼容性 | 低 | `LLMClient` 抽象接口，GLM/Qwen 各自实现，配置切换 provider |
| 私有化部署客户无外网访问大模型 | 高 | `raydata.ai.enabled` 配置开关，关闭时隐藏 AI 入口；提示客户需配置外网代理或本地大模型（V2.0 支持） |

### 7.2 文档与代码差异回写

> 开发中如发现文档与实际不一致，**以代码为准**，并将差异记录于此，同时回写更新第 4 节改造点和第 5 节执行清单。

| 日期 | 差异描述 | 决策（以代码为准） | 回写位置 |
|---|---|---|---|
| | | | |

### 7.3 阻塞记录

> 遇到阻塞时，状态改为 🟥，记录阻塞原因和备选方案。阻塞解除后恢复。

| 日期 | 阻塞原因 | 备选方案 | 解除时间 |
|---|---|---|---|
| | | | |

## 8. 执行日志

> 追加式记录：日期 / 操作 / 结论 / 遗留问题

- 2026-xx-xx 开工。执行顺序：配置 → LLMClient → PromptBuilder → ResultParser → AiService → AiController → 前端 SceneLayoutGenerator → BindingRecommender → UI → 集成测试 → 回归验证
- 2026-xx-xx 清单 1 完成：...（验证方式：...，验证结果：...）
- 2026-xx-xx 清单 2 完成：...
- 2026-xx-xx 发现文档与代码差异：...（已回写到第 7.2 节，并更新第 4 节/第 5 节）
- 2026-xx-xx 阻塞：...（已记录到第 7.3 节，状态转 🟥）
- 2026-xx-xx 阻塞解除：...（状态恢复 🟨）
- 2026-xx-xx 模块卡验收：...（验收标准 X/X 通过，回归验证通过，看板转 🟩）

---

**模块卡填写规范**：
1. 八段结构必须完整，不得省略任何一段
2. 执行清单的每一项必须可独立验证
3. 每项完成后立即验证，验证结论写入执行日志
4. 发现文档与代码不一致时，以代码为准，回写文档
5. 阻塞时状态转 🟥，解除后恢复 🟨
6. 完成后状态转 🟩，并在总纲 README.md 状态看板同步更新
