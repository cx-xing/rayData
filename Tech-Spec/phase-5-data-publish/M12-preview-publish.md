# M12 · 预览模式与发布

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P1 / Phase 5 数据发布 |
| 预估人天 | 4 |
| 前置依赖 | M10, M11 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现大屏编辑器的一键预览（运行态）与发布能力：预览模式隐藏所有编辑面板（物料/属性/图层树/工具栏/标尺/网格），生效数据绑定轮询、事件联动、3D 视角控制、漫游路径播放，禁用 GizmoManager/对齐辅助线/选中框/右键菜单；支持三档分辨率适配（1920x1080 / 2560x1440 / 3840x2160）；开发模式性能监控（FPS/DrawCall/内存，FPS<30 红色告警）；发布生成只读访问链接 `/dashboard/{projectId}/preview`。对应 PRD 功能 9。

## 2. 前置依赖

- **模块依赖**：
  - M10（场景保存与恢复）已完成：提供项目加载（GET /api/v1/projects/{id}）、版本兼容校验
  - M11（数据源与数据绑定）已完成：提供数据绑定引擎、HTTP 轮询（预览态生效）
- **基础设施依赖**：
  - MySQL 8.0+ 就绪（预览 token 存储，可选）
  - 路由系统就绪（M01 脚手架定义）
- **技术基线依赖**（见总纲第 2 节）：
  - Vue 3.4.x + Vue Router（预览态路由）
  - Babylon.js 7.x（`engine.performanceMonitor`、ArcRotateCamera）
  - Element Plus 2.7.x
- **全局规范依赖**：见总纲第 4 节（API 规范、安全规范-预览 token、错误码体系）

## 3. 现状

### 3.1 现有代码摸底（依赖模块已实现）

- **大屏编辑器布局**（M06/M08）：
  - 文件路径：`src/renderer/dashboard/DashboardEditor.vue`
  - 当前行为：编辑态含左侧物料面板、右侧属性面板、图层树、工具栏、标尺、网格
  - 存在问题：无运行态切换机制
  - 可复用：画布渲染主体可复用，编辑面板需条件隐藏

- **数据绑定引擎**（M11）：
  - 类名：`DataBindingEngine`、`HttpPoller`
  - 当前行为：编辑态可运行，但未区分预览态
  - 可复用：是（预览态直接启动轮询）

- **事件总线**（M09）：
  - 类名：`EventBus`、`ActionExecutor`
  - 当前行为：编辑态可触发联动
  - 可复用：是（预览态生效）

- **3D 场景运行时**（M07）：
  - 类名：`SceneRuntime`
  - 当前行为：ArcRotateCamera 视角控制已启用，GizmoManager 在大屏编辑器已禁用（M07 只读）
  - 可复用：是

### 3.2 参考实现（新建部分）

- **预览态路由**：独立路由 `/dashboard/:projectId/preview`，只读加载项目，不挂载编辑器 store 的编辑能力
- **性能监控**：Babylon.js `engine.performanceMonitor`，`scene.performancePriority` 可设为性能优先
- **分辨率适配**：CSS `transform: scale()` 按设计基准 1920x1080 等比缩放

## 4. 改造点

### 4.1 数据模型变更

**修改表**（项目表新增发布字段，复用 M14 `ray_project`）：

```sql
ALTER TABLE ray_project
  ADD COLUMN preview_token VARCHAR(64) COMMENT '预览访问 token（发布后生成）',
  ADD COLUMN published_at DATETIME COMMENT '发布时间',
  ADD COLUMN publish_status VARCHAR(20) DEFAULT 'draft' COMMENT 'draft/published';
```

### 4.2 API 设计

#### POST /api/v1/projects/{id}/publish（发布项目，生成预览 token）

**描述**：发布大屏项目，生成只读访问 token（可选；V1.0 简化，可不校验 token 直接访问）

**认证**：Bearer Token（JWT）

**请求体**：
```json
{ "generateToken": true }
```

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "projectId": 1,
    "previewUrl": "/dashboard/1/preview",
    "previewToken": "abc123xyz",
    "publishedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证 |
| 403 | 10002 | 无发布权限 |
| 404 | 20001 | 项目不存在 |

#### GET /api/v1/projects/{id}/preview（只读加载项目，无需登录或用 preview token）

**描述**：只读加载项目 JSON，用于预览态页面。无需登录态（或用 preview token 鉴权）。

**查询参数**：`?token=abc123xyz`（可选，启用 token 校验时必填）

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 1,
    "name": "车间监控大屏",
    "contentJson": { "version": "1.1", "meta": {}, "canvas": {}, "nodes2d": [], "scene3d": {}, "eventBus": [] },
    "sceneUrl": "https://minio.xxx/raydata/scenes/xxx.babylon",
    "publishedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 403 | 10002 | token 无效或项目未发布 |
| 404 | 20001 | 项目不存在 |

### 4.3 核心类/组件设计

**前端**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| `PreviewMode` | Service | 预览模式管理：切换运行态、隐藏编辑面板、启用数据绑定/事件、禁用编辑能力 | `enter() / exit()`、`isPreview() → boolean` |
| `PerformanceMonitor` | Service | 性能监控：FPS/DrawCall/内存，右上角浮窗显示，FPS<30 红色告警 | `start() / stop()`、`getMetrics() → { fps, drawCalls, memory }` |
| `ResolutionAdapter` | Service | 分辨率适配：三档预设，按比例缩放 | `apply(resolution: '1920x1080'\|'2560x1440'\|'3840x2160')`、`autoFit()` |
| `Publisher` | Service | 发布管理：调用 publish 接口，生成预览链接 | `publish(projectId) → Promise<{ previewUrl, token }>`、`copyLink(url)` |
| `usePreviewStore` | Pinia Store | 预览状态 | `isPreview: Ref<boolean>`、`resolution`、`showPerfMonitor` |
| `PreviewPage` | Page | 预览态路由页面 `/dashboard/:projectId/preview`，只读加载并渲染 | 路由组件 |
| `PerformanceOverlay` | Component | 性能监控浮窗（右上角，FPS/DrawCall/内存） | 展示型组件 |

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| `ProjectController` | Controller（扩展） | 新增 publish/preview 接口 |
| `ProjectService` | Service（扩展） | 发布逻辑、preview token 生成与校验 |

### 4.4 配置变更

```yaml
# application.yml 新增配置
raydata:
  preview:
    token-required: false       # V1.0 默认不强制 token（私有化内网），可选开启
    token-expire-days: 30       # token 有效期（启用时）
```

### 4.5 依赖变更

无（使用现有 Vue Router / Babylon.js / Element Plus）。

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。

- [ ] 1. 数据库迁移脚本编写 + 执行验证：`ray_project` 表新增 `preview_token`/`published_at`/`publish_status` 字段
- [ ] 2. 后端 `ProjectService` 扩展 publish/preview 逻辑 + 单元测试：token 生成（UUID）、preview 接口只读加载、token 校验（可选）
- [ ] 3. 后端 `ProjectController` 新增 publish/preview 接口 + 接口测试（curl/Postman），校验错误码（10002/20001）
- [ ] 4. 前端 `usePreviewStore` 实现 + 单元测试：isPreview/resolution/showPerfMonitor 状态
- [ ] 5. 前端 `PreviewMode.enter/exit` 实现 + 验证：
  - 隐藏编辑面板（物料/属性/图层树/工具栏/标尺/网格，v-if="!isPreview"）
  - 启用数据绑定轮询（启动 M11 `HttpPoller`）、事件联动（M09 `EventBus`）、3D 视角控制、漫游路径播放
  - 禁用 GizmoManager（M07 已禁用，确认）、对齐辅助线、选中框、右键菜单
  - Esc 退出预览
- [ ] 6. 前端 `PerformanceMonitor` 实现 + 验证：`engine.performanceMonitor` 采集 FPS/DrawCalls/内存，右上角浮窗显示，FPS<30 红色告警，仅在开发模式显示
- [ ] 7. 前端 `ResolutionAdapter` 实现 + 验证：三档预设（1920x1080/2560x1440/3840x2160），CSS transform scale 等比缩放，autoFit 自适应窗口
- [ ] 8. 前端 `PerformanceOverlay` 组件实现 + 验证：FPS/DrawCall/内存展示，告警样式
- [ ] 9. 前端 `PreviewPage` 路由页面实现 + 验证：路由 `/dashboard/:projectId/preview`，只读加载项目（GET preview 接口），渲染画布 + 启动数据绑定/事件
- [ ] 10. 前端 `Publisher` 实现 + 验证：调用 publish 接口，生成预览链接，复制链接到剪贴板，Toast 提示发布成功
- [ ] 11. 工具栏「预览」按钮 + Esc 退出 + 分辨率切换下拉框 UI 实现 + 验证
- [ ] 12. 异常处理验证：
  - 预览态数据请求失败：图表显示"数据加载中..."，3D 模型保留默认状态，不阻断其他组件
  - FPS<30 红色告警"渲染性能不足，建议降低模型精度或关闭发光效果"
  - 3D 场景加载超时（>10s）提示"3D 场景加载缓慢，请检查网络或模型文件大小"
- [ ] 13. 集成测试 + 端到端验证：
  - 编辑态点击预览 → 隐藏面板 → 数据轮询生效 → 事件联动生效 → Esc 退出恢复编辑态
  - 发布 → 生成链接 → 新窗口打开预览态页面 → 只读渲染
  - 三档分辨率切换 → 等比缩放正确
  - 性能监控浮窗显示 → FPS<30 告警
- [ ] 14. 回归验证：M10 项目加载正常、M11 数据绑定正常、M09 事件联动正常、编辑态功能不破坏
- [ ] 15. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 预览模式：一键切换运行态，隐藏编辑面板（物料/属性/图层树/工具栏/标尺/网格）
- [ ] 预览态生效：数据绑定轮询、事件联动、3D 视角控制（ArcRotateCamera）、漫游路径播放
- [ ] 预览态禁用：GizmoManager、对齐辅助线、选中框、右键菜单
- [ ] 分辨率适配：1920x1080 / 2560x1440 / 3840x2160 三档预设，按比例缩放
- [ ] 性能监控：开发模式右上角显示 FPS/DrawCall/内存，FPS<30 红色告警
- [ ] 3D 场景加载超时（>10s）提示
- [ ] 发布功能：生成独立访问链接 `/dashboard/{projectId}/preview`，只读访问
- [ ] API 接口符合设计（publish/preview，错误码 10002/20001）
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过（预览切换 + 发布访问 + 分辨率 + 性能监控）
- [ ] 回归验证通过（M09/M10/M11 功能不破坏，编辑态正常）
- [ ] 代码符合项目规范（命名、风格、安全：preview token 鉴权）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 预览态性能不足（FPS<30） | 中 | 性能监控告警，提示降低模型精度/关闭发光；`scene.performancePriority` 设为 BackwardCompatibleLimit |
| 预览态与编辑态状态污染 | 中 | `PreviewMode.enter/exit` 严格隔离，退出时恢复编辑态 store；预览态路由独立页面不共享编辑 store |
| 发布链接未授权访问（内网泄露） | 中 | V1.0 私有化内网默认不强制 token；可选启用 token 校验（配置项），token 30 天有效期 |
| 3D 场景加载超时无反馈 | 低 | 加载启动计时器，>10s 提示"3D 场景加载缓慢"，不阻断 2D 组件渲染 |
| 分辨率缩放导致 2D 组件交互偏移 | 中 | `transform: scale()` 配合 `transform-origin: 0 0`，pointer 事件坐标需反算缩放比例 |
| 预览态数据请求失败整屏白屏 | 中 | 单组件数据失败只影响该组件（显示"数据加载中..."），不阻断其他组件和 3D 场景 |
| 预览 token 安全性 | 中 | token 使用 UUID + 项目 ID 绑定，启用时后端校验，日志脱敏 |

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

- 2026-xx-xx 开工。执行顺序：数据库迁移 → 后端 publish/preview 接口 → 前端 PreviewStore → PreviewMode → PerformanceMonitor → ResolutionAdapter → PreviewPage → Publisher → UI → 集成测试 → 回归验证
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
