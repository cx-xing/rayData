# M11 · 数据源与数据绑定

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P1 / Phase 5 数据发布 |
| 预估人天 | 6 |
| 前置依赖 | M09 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现大屏编辑器的数据驱动能力：提供静态 JSON / CSV 文件 / HTTP API 三种数据源管理（含测试连接、字段采样预览），支持字段映射到组件属性（图表 X/Y 轴、3D 模型材质颜色/发光强度/显隐），支持转换规则（线性映射/阈值判断/枚举映射），数据绑定引擎订阅数据变化并执行映射更新组件属性。HTTP 轮询由后端代理（避免跨域）。对应 PRD 功能 10（静态数据源管理）+ 功能 7（属性面板数据绑定部分）。

## 2. 前置依赖

- **模块依赖**：
  - M09（2D/3D 融合交互）已完成：提供 `useEventStore`、组件属性更新机制（`useDashboardStore`、M07 `MaterialOverrideManager`），数据触发器（data-threshold）依赖本模块数据源
- **基础设施依赖**：
  - MySQL 8.0+ 就绪（数据源表，可选持久化）
  - 后端 HTTP 代理服务就绪（避免前端跨域）
- **技术基线依赖**（见总纲第 2 节）：
  - Spring Boot 2.7.x + MyBatis-Plus 3.5.x（后端数据源代理 + 持久化）
  - Pinia 2.1.x、Element Plus 2.7.x、ECharts 5.5.x、Babylon.js 7.x
- **全局规范依赖**：见总纲第 4 节（API 规范、数据库规范、错误码体系 50001/50002、安全规范、日志规范）
- **关联总纲架构**：数据绑定流（属性面板配置数据源 → 后端代理 HTTP 轮询 → 前端接收数据 → 字段映射 → 更新组件属性）

## 3. 现状

### 3.1 现有代码摸底（依赖模块已实现）

- **组件属性更新**（M06/M08）：
  - `useDashboardStore.updateNodeData(id, data)` / `updateNodeStyle(id, style)` / `setNodeVisible(id, visible)`
  - 可复用：是（数据绑定引擎调用更新 2D 组件）
- **3D 材质覆盖**（M07）：
  - `MaterialOverrideManager.applyOverride(nodeId, { albedoColor?, alpha?, emissiveColor?, emissiveIntensity? })`
  - 可复用：是（数据绑定引擎调用更新 3D 模型材质）
- **事件总线**（M09）：
  - `EventBus`、`useEventStore`
  - 数据触发器（data-threshold）的 `payload.dataSourceId/field/operator/threshold` 依赖本模块数据源实例
  - 可复用：是（数据值变化时通过 EventBus 触发数据触发器）

### 3.2 参考实现（新建部分）

- **HTTP 代理**：后端 `RestTemplate`/`WebClient` 转发请求，避免浏览器 CORS；超时 10s
- **CSV 解析**：前端 `papaparse` 或后端解析；V1.0 前端解析（≤1MB ≤10000 行），UTF-8/GBK 编码自动检测
- **JSONPath**：前端 `jsonpath-plus` 库取值（静态 JSON 数据源）
- **轮询**：前端 `setInterval` 按配置间隔请求后端代理接口（5s-3600s）

## 4. 改造点

### 4.1 数据模型变更

**新建表**（数据源持久化，可选；V1.0 可仅前端内存，本卡提供表结构供选择）：

```sql
CREATE TABLE ray_datasource (
  id              BIGINT PRIMARY KEY AUTO_INCREMENT,
  project_id      BIGINT NOT NULL COMMENT '所属项目 ID',
  name            VARCHAR(100) NOT NULL COMMENT '数据源名称',
  type            VARCHAR(20) NOT NULL COMMENT '类型：static_json/csv/http_api',
  config_json     JSON NOT NULL COMMENT '配置（URL/headers/interval/csvContent/jsonText 等）',
  status          VARCHAR(20) DEFAULT 'untested' COMMENT '状态：normal/error/untested',
  last_tested_at  DATETIME COMMENT '最后测试时间',
  created_at      DATETIME DEFAULT NOW(),
  updated_at      DATETIME DEFAULT NOW(),
  created_by      BIGINT,
  updated_by      BIGINT,
  deleted         TINYINT DEFAULT 0 COMMENT '软删除：0未删 1已删'
);

CREATE INDEX idx_datasource_project ON ray_datasource(project_id, deleted);
CREATE INDEX idx_datasource_type ON ray_datasource(project_id, type, deleted);
```

**配置 JSON 结构**（按类型）：

```json
// static_json
{ "jsonText": "{...}", "jsonPath": "$.data[*]" }
// csv
{ "fileName": "data.csv", "delimiter": ",", "encoding": "auto" }
// http_api
{ "url": "https://api.xxx/data", "method": "GET", "headers": {}, "interval": 5, "timeout": 10000 }
```

### 4.2 API 设计

#### POST /api/v1/datasources/test（测试数据源连接）

**描述**：测试数据源连接，代理 HTTP 请求避免跨域。静态 JSON/CSV 解析校验，HTTP API 发起一次请求。

**认证**：Bearer Token（JWT）

**请求体**：
```json
{
  "type": "http_api",
  "config": { "url": "https://api.xxx/data", "method": "GET", "headers": {}, "timeout": 10000 }
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| type | string | 是 | static_json/csv/http_api | 数据源类型 |
| config | object | 是 | 符合对应类型配置 | 配置对象 |
| config.url | string | http_api 必填 | URL 格式 | HTTP API 地址（仅 http_api） |
| config.method | string | http_api 必填 | GET | 请求方法（V1.0 仅 GET） |
| config.headers | object | 否 | key-value | 请求头 |
| config.timeout | number | 否 | 1000-30000，默认 10000 | 超时毫秒 |
| config.jsonText | string | static_json 必填 | ≤100KB，合法 JSON | JSON 文本 |
| config.jsonPath | string | 否 | JSONPath 语法 | 取值路径 |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "status": "normal",
    "sample": [ { "field1": "value1" }, { "field1": "value2" } ],
    "fields": [ { "name": "field1", "type": "string", "sampleValue": "value1" } ],
    "statusCode": 200,
    "testedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数校验失败 |
| 401 | 10001 | 未认证 |
| 502 | 50001 | 数据源连接失败（HTTP 请求失败/超时） |
| 422 | 50002 | 数据格式错误（JSON 解析失败/CSV 格式错误） |

#### GET /api/v1/datasources（数据源列表）

**描述**：查询指定项目的数据源列表

**认证**：Bearer Token（JWT）

**查询参数**：`?projectId=1&type=http_api`

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "records": [ { "id": 1, "name": "设备 API", "type": "http_api", "status": "normal", "lastTestedAt": "" } ],
    "total": 1
  }
}
```

#### POST /api/v1/datasources（新增数据源，可选持久化）

**描述**：新增数据源配置

**请求体**：`{ "projectId": 1, "name": "设备 API", "type": "http_api", "config": {} }`

**成功响应**（201 Created）：`{ "code": 200, "data": { "id": 1 } }`

#### PUT /api/v1/datasources/{id}（更新数据源）
#### DELETE /api/v1/datasources/{id}（删除数据源，被引用时返回 50003 提示）

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 422 | 50003 | 数据源被 N 个组件引用，禁止删除 |

### 4.3 核心类/组件设计

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| `DataSourceController` | Controller | 数据源 CRUD + test 接口 |
| `DataSourceService` | Service | 数据源业务逻辑 |
| `DataSourceServiceImpl` | Service Impl | 业务实现 |
| `DataSourceTester` | Service | 测试连接（静态 JSON/CSV 解析、HTTP 代理请求） |
| `HttpProxyClient` | Service | HTTP 代理客户端（RestTemplate，超时控制，避免跨域） |
| `DataSourceMapper` | Mapper | MyBatis-Plus 数据访问 |
| `DataSource` | Entity | `ray_datasource` 表实体 |
| `DataSourceDto` | DTO | 请求/响应传输对象 |

**前端**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| `DataSourceManager` | Service | 数据源管理（CRUD、列表、搜索、重命名、复制、删除） | `create()/update()/delete()/list()/search()` |
| `DataSourceTester` | Service | 调用后端 test 接口，展示采样结果 | `test(config) → Promise<TestResult>` |
| `DataBindingEngine` | Service | 数据绑定引擎：订阅数据变化，执行映射表达式，更新组件属性 | `bind(bindingConfig) → Subscription`、`unbind(id)`、`notify(dataSourceId, data)` |
| `FieldMapper` | Service | 字段映射：数据字段 → 组件属性路径 | `map(data, mapping) → MappedValue` |
| `TransformRule` | Service（基类） | 转换规则基类 | `apply(value) → TransformedValue` |
| `LinearMapRule` | Service（继承） | 线性映射：输入范围 → 输出范围 | `apply(value) → number` |
| `ThresholdRule` | Service（继承） | 阈值判断：值区间 → 固定输出 | `apply(value) → any` |
| `EnumMapRule` | Service（继承） | 枚举映射：值 → 输出 | `apply(value) → any` |
| `HttpPoller` | Service | HTTP 轮询器（setInterval，5s-3600s） | `start(config, callback)`、`stop()` |
| `useDataSourceStore` | Pinia Store | 数据源列表、状态管理 | `sources: Ref<DataSource[]>`、`addSource()/updateSource()/removeSource()` |
| `DataSourcePanel` | Component | 数据源管理面板（左侧列表按类型分组，搜索/重命名/复制/删除） | 配置型组件 |
| `FieldMappingConfig` | Component | 字段映射配置表单（数据源字段 → 组件属性，转换规则选择） | 配置型组件 |

### 4.4 配置变更

```yaml
# application.yml 新增配置
raydata:
  datasource:
    http-proxy-timeout: 10000      # HTTP 代理超时（ms）
    max-concurrent-polls: 10       # 单场景最大并发轮询数
    csv-max-size: 1MB              # CSV 文件大小限制
    csv-max-rows: 10000            # CSV 最大行数
    static-json-max-size: 100KB    # 静态 JSON 大小限制
```

### 4.5 依赖变更

```xml
<!-- 后端：HTTP 代理（Spring Boot 已含 RestTemplate，无需新增） -->
<!-- CSV 解析（后端可选，V1.0 前端解析） -->
```

```json
// 前端 package.json 新增（如未引入）
// papaparse: ^5.4.x  ← CSV 解析
// jsonpath-plus: ^9.x  ← JSONPath 取值
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。

- [ ] 1. 数据库迁移脚本编写 + 执行验证：`ray_datasource` 表 + 索引
- [ ] 2. 后端 `DataSource` 实体 + `DataSourceDto` + `DataSourceMapper` 编写 + 编译验证（`mvn compile`）
- [ ] 3. 后端 `DataSourceTester` 实现 + 单元测试：
  - 静态 JSON：JSON 解析 + JSONPath 取值，返回前 20 条采样
  - CSV：解析为对象数组，第一行表头，返回前 20 条采样
  - HTTP API：`HttpProxyClient` 代理请求，超时 10s，返回状态码 + 前 20 条
- [ ] 4. 后端 `HttpProxyClient` 实现 + 单元测试：RestTemplate 代理转发，超时控制，错误码 50001/50002
- [ ] 5. 后端 `DataSourceService`/`DataSourceController` 实现 + 接口测试（curl/Postman）：test/list/create/update/delete，校验错误码（50001/50002/50003）
- [ ] 6. 前端 `useDataSourceStore` 实现 + 单元测试：sources 列表 CRUD、按类型分组、搜索、状态管理
- [ ] 7. 前端 `DataSourceTester` 实现 + 单元测试：调用后端 test 接口，展示采样结果和字段列表
- [ ] 8. 前端 `DataSourcePanel` UI 实现 + 验证：左侧列表按类型分组，显示名称/类型/状态/最后更新时间，搜索/重命名/复制/删除（被引用提示）
- [ ] 9. 前端 CSV 解析实现 + 单元测试：papaparse 解析，UTF-8/GBK 编码自动检测，≤1MB ≤10000 行限制，错误定位行号
- [ ] 10. 前端 `TransformRule` 体系实现 + 单元测试：
  - `LinearMapRule`：输入范围 [min,max] → 输出范围 [outMin,outMax]
  - `ThresholdRule`：值区间 → 固定输出（如 <60蓝/60-80黄/>80红）
  - `EnumMapRule`：值 → 输出（如 运行→绿色/停机→灰色/故障→红色）
- [ ] 11. 前端 `FieldMapper` 实现 + 单元测试：数据字段 → 组件属性路径映射（图表 X/Y 轴、3D 材质颜色/发光强度/显隐）
- [ ] 12. 前端 `DataBindingEngine` 实现 + 单元测试：订阅数据变化、执行映射、更新组件属性（调 `useDashboardStore` 或 `MaterialOverrideManager`）、异常捕获不阻断
- [ ] 13. 前端 `HttpPoller` 实现 + 单元测试：setInterval 按间隔（5s-3600s）请求后端代理，停止/重启，失败保留上次成功数据
- [ ] 14. 前端 `FieldMappingConfig` UI 实现 + 验证：属性面板数据绑定配置，选择数据源 → 字段映射表单 → 转换规则选择 → 实时预览
- [ ] 15. 数据触发器集成（M09）：数据值变化时通过 `EventBus` 触发 data-threshold 触发器，验证阈值判断联动
- [ ] 16. 集成测试 + 端到端验证：
  - 静态 JSON → 图表 X/Y 轴映射 → 图表渲染
  - CSV 上传 → 3D 模型材质颜色映射（阈值）→ 模型变色
  - HTTP API 轮询（5s）→ 仪表盘数据更新 → 数据超阈值触发 3D 发光
  - 数据源被引用时删除 → 提示"被 N 个组件引用"
- [ ] 17. 回归验证：M09 事件联动正常（数据触发器生效）、M06/M08 组件属性更新正常
- [ ] 18. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 数据源 3 类全部可用：静态 JSON（≤100KB，JSONPath）、CSV（≤1MB ≤10000 行，UTF-8/GBK 自动检测）、HTTP API（GET/Headers/轮询 5s-3600s/超时 10s）
- [ ] 数据源管理面板：左侧列表按类型分组，显示名称/类型/状态/最后更新时间，支持搜索/重命名/复制/删除
- [ ] 测试连接：静态 JSON/CSV 解析校验返回前 20 条，HTTP API 返回状态码 + 前 20 条
- [ ] 字段映射：数据字段 → 组件属性（图表 X/Y 轴、3D 材质颜色/发光强度/显隐）
- [ ] 转换规则 3 类可用：线性映射、阈值判断、枚举映射
- [ ] 数据绑定引擎：订阅数据变化、执行映射、更新组件属性、异常不阻断
- [ ] HTTP 轮询：前端 setInterval 按配置间隔请求后端代理（避免跨域）
- [ ] 数据源被引用时删除提示"被 N 个组件引用"
- [ ] API 接口符合设计（test/list/create/update/delete，错误码 50001/50002/50003）
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过（3 个端到端数据驱动场景验证通过）
- [ ] 回归验证通过（M09/M06/M08 功能不破坏）
- [ ] 代码符合项目规范（命名、风格、安全：HTTP 代理超时、跨域处理、文件大小限制）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| HTTP API 跨域（浏览器 CORS 限制） | 高 | 后端 `HttpProxyClient` 代理转发，前端不直连第三方 API；V1.0 前端只请求后端代理接口 |
| HTTP 轮询性能（多个数据源并发请求） | 中 | 单场景并发请求数 ≤10（总纲性能要求），`HttpPoller` 统一调度，超限告警；间隔最小 5s |
| CSV 编码识别失败 | 中 | UTF-8/GBK 自动检测，失败提示"编码无法识别"，提供手动选择编码下拉框 |
| 数据源配置泄露敏感 Headers（API Key） | 高 | Headers 在后端加密存储（AES），日志脱敏，前端编辑时掩码显示 |
| 数据绑定循环更新（A 绑定 B，B 变化触发 A 更新） | 中 | `DataBindingEngine` 维护更新栈，同属性路径正在更新时跳过二次更新 |
| HTTP 请求超时阻塞 | 中 | `HttpProxyClient` 超时 10s，超时返回 50001，前端保留上次成功数据不清空 |
| 大数据量图表渲染卡顿 | 中 | ECharts 单图表 ≤10000 点（总纲性能要求），超限前端采样降点 |
| 数据源持久化是否启用（V1.0 可选） | 中 | 提供 `ray_datasource` 表结构，V1.0 默认持久化到项目 JSON（随 M10 保存），独立表作为可选增强；差异回写第 7.2 节 |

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

- 2026-xx-xx 开工。执行顺序：数据库迁移 → 后端实体/Tester/HttpProxyClient/Service/Controller → 前端 store/Tester/Panel → CSV 解析 → TransformRule → FieldMapper → DataBindingEngine → HttpPoller → UI → 集成测试 → 回归验证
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
