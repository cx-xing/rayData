# M10 · 场景保存与恢复

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 4 融合持久化 |
| 预估人天 | 5 |
| 前置依赖 | M05, M09 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现 3D 编辑器和大屏编辑器双模块的持久化能力：3D 编辑器 Ctrl+S 保存 .babylon 场景文件至 MinIO（复用 M05 SceneSerializer）；大屏编辑器 Ctrl+S 保存大屏项目 JSON 至 MySQL（含 2D 组件、3D 场景引用、节点覆盖、事件总线配置）；双模块均支持 IndexedDB 自动草稿（Dexie.js，每 30 秒）、离开未保存提示、版本兼容校验。对应 PRD 功能 8。

## 2. 前置依赖

- **模块依赖**：
  - M05（3D 场景导出与模型库）已完成：提供 `SceneSerializer.Serialize()` 序列化能力、`POST /api/v1/scenes/upload` 上传接口
  - M09（2D/3D 融合交互）已完成：提供 `useEventStore` 事件配置（需序列化到 `eventBus` 数组）
- **基础设施依赖**：
  - MySQL 8.0+ 就绪（项目表存储大屏项目 JSON）
  - MinIO 就绪（.babylon 场景文件存储）
  - 浏览器 IndexedDB 就绪（草稿存储）
- **技术基线依赖**（见总纲第 2 节）：
  - Dexie.js 4.x（IndexedDB 封装）
  - Spring Boot 2.7.x + MyBatis-Plus 3.5.x（后端项目 CRUD）
  - Babylon.js 7.x（SceneSerializer）
- **全局规范依赖**：见总纲第 4 节（API 规范、数据库规范、错误码体系、安全规范）

## 3. 现状

### 3.1 现有代码摸底（依赖模块已实现）

- **3D 场景序列化**（M05）：
  - 文件路径：`src/renderer/scene/export/SceneSaver.ts`
  - 类名：`SceneSaver`
  - 关键方法：`serialize(scene) → object`、`upload(serialized, filename) → Promise<{ url, sceneId }>`
  - 当前行为：`SceneSerializer.Serialize(scene)` 序列化为 JSON，调用 `POST /api/v1/scenes/upload` 上传至 MinIO，返回 URL 和元数据 ID
  - 可复用：是（M10 直接调用，不重复实现）

- **后端场景上传接口**（M05）：
  - 接口：`POST /api/v1/scenes/upload`
  - 行为：接收 .babylon JSON，存 MinIO，元数据存 `ray_scene` 表，返回 `{ url, sceneId }`
  - 可复用：是

- **大屏项目数据**（M06/M08/M09 累积）：
  - `useDashboardStore`：nodes2d 列表、canvas 配置
  - `useEventStore`（M09）：eventBus 配置
  - 3D 场景引用：sceneUrl、initialBookmark、nodeOverrides、nodeBindings
  - 当前行为：仅在内存，未持久化
  - 存在问题：无保存机制，刷新即丢失

### 3.2 参考实现（新建部分）

- **Dexie.js 草稿库**：参考 Dexie 官方 best practice，定义 `ray_drafts` 表，按 `type` 区分 3d/dashboard
- **版本兼容**：参考 semver 思路，主版本相同即可加载（V1.x 兼容 V1.0/V1.1，V1.0 不加载 V1.1 因 3D 架构变更）

## 4. 改造点

### 4.1 数据模型变更

**修改表**（大屏项目存储，复用 M14 项目表，新增 JSON 字段或独立表）：

```sql
-- 若 M14 已建 ray_project 表，则新增 content_json 字段（如未含）
-- 大屏项目 JSON 存储字段（MySQL JSON 类型）
ALTER TABLE ray_project
  ADD COLUMN content_json JSON COMMENT '大屏项目 JSON（RayData Dashboard Schema v1.1）',
  ADD COLUMN scene_url VARCHAR(512) COMMENT '引用的 3D 场景文件 MinIO URL';
```

> 说明：若 M14 未建表，本卡补充建表脚本；若已建，仅 ALTER。以 M14 实际实现为准，差异回写到第 7.2 节。

**IndexedDB 草稿表**（前端 Dexie.js，无 SQL）：

```typescript
// Dexie 数据库定义
db.version(1).stores({
  ray_drafts: 'id, type, updatedAt'  // 主键 id，索引 type/updatedAt
});

interface DraftRecord {
  id: string;          // 草稿 ID（3d:{sceneId} 或 dashboard:{projectId}）
  type: '3d' | 'dashboard';
  content: any;        // 3D: serialized scene object；dashboard: 项目 JSON
  updatedAt: number;   // Date.now()
}
```

**大屏项目 JSON Schema v1.1**（顶层结构）：

```json
{
  "version": "1.1",
  "meta": { "name": "", "thumbnail": "", "createdAt": "", "updatedAt": "", "author": "" },
  "canvas": { "width": 1920, "height": 1080, "background": "", "grid": {} },
  "nodes2d": [
    { "id": "", "type": "", "name": "", "position": {}, "size": {}, "style": {}, "dataBinding": {}, "events": {} }
  ],
  "scene3d": {
    "sceneUrl": "",
    "initialBookmark": "",
    "nodeOverrides": [ { "nodeId": "", "materialOverride": {}, "visibilityOverride": true } ],
    "nodeBindings": [ { "nodeId": "", "dataBinding": {}, "events": {} } ]
  },
  "eventBus": [ { "id": "", "trigger": {}, "action": {}, "enabled": true } ]
}
```

### 4.2 API 设计

**新增/复用接口**：

#### PUT /api/v1/projects/{id}（更新大屏项目 JSON）

**描述**：更新指定大屏项目的 JSON 内容（含 2D 组件、3D 场景引用、事件总线配置）

**认证**：Bearer Token（JWT）

**请求体**：
```json
{
  "name": "车间监控大屏",
  "contentJson": { "version": "1.1", "meta": {}, "canvas": {}, "nodes2d": [], "scene3d": {}, "eventBus": [] },
  "sceneUrl": "https://minio.xxx/raydata/scenes/xxx.babylon",
  "thumbnail": "https://minio.xxx/raydata/thumbnails/xxx.png"
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| name | string | 是 | 1-100 字符 | 项目名称 |
| contentJson | object | 是 | 符合 Schema v1.1，≤ 5MB | 大屏项目 JSON |
| sceneUrl | string | 否 | URL 格式，≤ 512 字符 | 3D 场景文件 MinIO URL |
| thumbnail | string | 否 | URL 格式 | 缩略图 URL |

**成功响应**（200 OK）：
```json
{ "code": 200, "msg": "success", "data": { "id": 1, "updatedAt": "2026-08-15T10:00:00Z" } }
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数校验失败（contentJson 格式错误/超限） |
| 401 | 10001 | 未认证 |
| 403 | 10002 | 无项目编辑权限 |
| 404 | 20001 | 项目不存在 |
| 413 | 20003 | 项目 JSON 超过 5MB 限制 |

#### GET /api/v1/projects/{id}（加载大屏项目）

**描述**：加载指定大屏项目的完整 JSON

**认证**：Bearer Token（JWT）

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
    "thumbnail": "",
    "createdAt": "2026-08-01T10:00:00Z",
    "updatedAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证 |
| 403 | 10002 | 无项目访问权限 |
| 404 | 20001 | 项目不存在 |

#### POST /api/v1/projects/{id}/autosave（服务端自动保存，可选）

**描述**：自动保存草稿到服务端（可选，V1.0 主要走 IndexedDB，此接口供多端协作预留）

**认证**：Bearer Token（JWT）

**请求体**：
```json
{ "contentJson": {}, "draftId": "dashboard:1" }
```

**成功响应**（200 OK）：
```json
{ "code": 200, "msg": "success", "data": { "savedAt": "2026-08-15T10:00:00Z" } }
```

**复用接口**：
- `POST /api/v1/scenes/upload`（M05 已定义）：3D 场景文件上传至 MinIO

### 4.3 核心类/组件设计

**前端**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| `SceneSaver` | Service（复用 M05） | 3D 场景序列化 + 上传 MinIO | `save(scene, filename) → Promise<{ url, sceneId }>` |
| `ProjectSaver` | Service | 大屏项目 JSON 组装 + 调用 PUT 接口落库 | `save(projectId, stores) → Promise<void>`、`buildProjectJson(stores) → ProjectJson`、`load(projectId) → Promise<ProjectJson>` |
| `DraftManager` | Service | IndexedDB 草稿管理（Dexie.js 封装），3D/大屏各自独立 | `saveDraft(id, type, content) → Promise<void>`、`loadDraft(id) → Promise<DraftRecord \| null>`、`listDrafts(type) → Promise<DraftRecord[]>`、`deleteDraft(id) → Promise<void>` |
| `VersionCompatibilityChecker` | Service | 版本兼容校验 | `check(version) → { compatible: boolean, reason?: string }`、`canLoad(currentVersion, targetVersion) → boolean` |
| `AutoSaveScheduler` | Service | 30 秒定时自动保存调度器 | `start(callback) → void`、`stop() → void`、`isDirty() → boolean` |
| `LeaveGuard` | Service | 离开提示（beforeunload + 路由守卫） | `enable() / disable()`、`setDirtyChecker(fn)` |
| `useSaveStore` | Pinia Store | 保存状态（saving/drafting/dirty） | `status: Ref<'idle'\|'saving'\|'success'\|'failed'>`、`lastSavedAt` |

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| `ProjectController` | Controller | 项目 CRUD（PUT/GET/autosave 接口） |
| `ProjectService` | Service | 项目业务逻辑（JSON 校验、权限校验） |
| `ProjectServiceImpl` | Service Impl | 业务实现 |
| `ProjectMapper` | Mapper | MyBatis-Plus 数据访问 |
| `Project` | Entity | `ray_project` 表实体 |
| `ProjectDto` | DTO | 请求/响应传输对象 |

### 4.4 配置变更

```yaml
# application.yml 新增配置
raydata:
  project:
    max-json-size: 5MB          # 大屏项目 JSON 最大尺寸
    autosave-enabled: false     # V1.0 默认关闭服务端自动保存（走前端 IndexedDB）
    thumbnail-width: 320        # 缩略图宽度
```

### 4.5 依赖变更

```xml
<!-- 后端：无新增（MyBatis-Plus 已在 M01 引入） -->
```

```json
// 前端 package.json（已在总纲基线，无新增）
// dexie: 4.x  ← 已在技术栈基线
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。

- [ ] 1. 数据库迁移脚本编写 + 执行验证：`ray_project` 表新增 `content_json`/`scene_url` 字段（或建表，以 M14 实际为准）
- [ ] 2. 后端 `Project` 实体 + `ProjectDto` + `ProjectMapper` 编写 + 编译验证（`mvn compile`）
- [ ] 3. 后端 `ProjectService`/`ProjectServiceImpl` 实现 + 单元测试：JSON 大小校验（≤5MB）、权限校验、更新时间戳
- [ ] 4. 后端 `ProjectController` 实现 PUT/GET/autosave 接口 + 接口测试（curl/Postman），校验错误码（20001/20003/40001）
- [ ] 5. 前端 `DraftManager` 实现（Dexie.js）+ 单元测试：saveDraft/loadDraft/listDrafts/deleteDraft，3D 和 dashboard 类型隔离
- [ ] 6. 前端 `VersionCompatibilityChecker` 实现 + 单元测试：V1.x 加载 V1.0/V1.1 通过、V1.0 加载 V1.1 拒绝并返回原因
- [ ] 7. 前端 `ProjectSaver.buildProjectJson` 实现 + 单元测试：从 `useDashboardStore`/`useEventStore`/3D 场景引用组装 Schema v1.1 JSON
- [ ] 8. 前端 `ProjectSaver.save`/`load` 实现 + 单元测试：调用 PUT/GET 接口，异常时保留草稿不覆盖当前状态
- [ ] 9. 前端 `SceneSaver` 集成（复用 M05）：3D 编辑器 Ctrl+S → serialize → upload MinIO → 元数据存 MySQL
- [ ] 10. 前端 `AutoSaveScheduler` 实现 + 单元测试：30 秒定时触发 DraftManager.saveDraft，仅在 dirty 时保存
- [ ] 11. 前端 `LeaveGuard` 实现 + 验证：未保存变更关闭/刷新弹窗"有未保存的修改，是否保存？"，路由切换守卫
- [ ] 12. 前端 Ctrl+S 快捷键绑定 + 工具栏保存按钮：3D 编辑器调 SceneSaver，大屏编辑器调 ProjectSaver，保存中 loading 态
- [ ] 13. 加载流程实现 + 验证：GET 项目 JSON → 版本校验 → 反序列化到各 store → 3D 场景 URL 失效提示重新导入（保留 2D 和事件配置）
- [ ] 14. 异常处理验证：保存失败保留草稿 + Toast、JSON 解析失败不覆盖当前状态 + Toast、URL 失效提示、IndexedDB 写入失败提示手动导出
- [ ] 15. 集成测试 + 端到端验证：
  - 3D 编辑器保存 → MinIO 有文件 + MySQL 有元数据
  - 大屏编辑器保存 → MySQL 有 content_json + 刷新后恢复
  - 30 秒自动草稿 → 崩溃后重启恢复
  - 版本不兼容提示
- [ ] 16. 回归验证：M05 场景导出正常、M09 事件配置序列化/反序列化正常、M06/M08 组件状态恢复正常
- [ ] 17. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 3D 编辑器 Ctrl+S：SceneSerializer 序列化 → 上传 MinIO → 元数据存 MySQL，≤2 秒反馈
- [ ] 大屏编辑器 Ctrl+S：项目 JSON 存 MySQL，引用 3D 场景 URL 存 MinIO，≤1 秒反馈
- [ ] 大屏项目 JSON 符合 Schema v1.1（version/meta/canvas/nodes2d/scene3d/eventBus 完整）
- [ ] 自动草稿：每 30 秒保存到 IndexedDB（Dexie.js），3D 和大屏各自独立
- [ ] 离开提示：未保存变更关闭/刷新页面弹窗
- [ ] 版本兼容：V1.x 可加载 V1.0/V1.1，V1.0 不可加载 V1.1（提示不兼容）
- [ ] 保存失败保留草稿 + Toast 提示
- [ ] JSON 解析失败不覆盖当前编辑器状态
- [ ] 3D 场景文件 URL 失效提示重新导入，保留 2D 组件和事件配置
- [ ] API 接口符合设计（路径、方法、入参出参、错误码 20001/20003/40001）
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过
- [ ] 回归验证通过（M05/M06/M08/M09 功能不破坏）
- [ ] 代码符合项目规范（命名、风格、安全：JSON 大小限制、权限校验）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 大屏项目 JSON 过大（组件多+事件多） | 中 | 后端限制 ≤5MB，超限返回 413/20003；前端保存前估算大小，超限提示用户拆分 |
| IndexedDB 写入失败（存储空间不足/隐私模式） | 中 | DraftManager 捕获异常，Toast 提示"草稿保存失败，请手动导出 JSON" |
| 并发保存冲突（多标签页同时编辑同项目） | 低 | V1.0 单租户私有化，不处理并发；PUT 接口用 updatedAt 乐观锁（后续迭代） |
| 3D 场景文件 URL 失效（MinIO 文件被删） | 中 | 加载时校验 sceneUrl 可达性，失效提示"3D 场景文件丢失，请重新导入"，保留 2D 和事件配置 |
| 版本不兼容导致加载崩溃 | 高 | 加载前 `VersionCompatibilityChecker.check`，不兼容直接拒绝并提示，不进入解析流程 |
| 自动草稿性能影响（30 秒序列化大场景） | 中 | AutoSaveScheduler 仅在 dirty 时保存，序列化在 requestIdleCallback 执行，避免阻塞渲染 |
| `ray_project` 表是否已由 M14 创建 | 中 | 执行清单第 1 项先确认 M14 实现，建表或 ALTER 二选一，差异回写第 7.2 节 |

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

- 2026-xx-xx 开工。执行顺序：数据库迁移 → 后端实体/Service/Controller → 前端 DraftManager → VersionChecker → ProjectSaver → AutoSaveScheduler → LeaveGuard → 集成测试 → 回归验证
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
