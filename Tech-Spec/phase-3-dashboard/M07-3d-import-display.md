# M07 · 3D 场景导入与只读展示

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 3 大屏核心 |
| 预估人天 | 4 |
| 前置依赖 | M02, M05, M06 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现大屏编辑器导入 3D 编辑器导出的 `.babylon` 场景文件，以只读模式渲染 3D 场景（禁用变换手柄，保留视角控制），解析模型节点锚点供后续数据绑定与事件联动引用，并建立材质覆盖层机制以避免破坏 3D 编辑器原始材质。本模块为纯前端模块，无数据库/API 变更（复用 M05 的场景文件 API）。

## 2. 前置依赖

- **模块依赖**：
  - 依赖 M02（Babylon.js 引擎基座）已完成，提供 Engine/Scene 初始化能力
  - 依赖 M05（3D 场景导出与模型库）已完成，提供 `.babylon` 场景文件下载 API（MinIO 文件 URL）
  - 依赖 M06（大屏画布与 2D 组件库）已完成，提供画布容器（3D 画布定位为底层渲染，z-index 低于 2D DOM 层）
- **基础设施依赖**：
  - Babylon.js 7.x（@babylonjs/core + @babylonjs/loaders + @babylonjs/materials）已纳入依赖
  - MinIO 文件存储就绪（M05 导出的 .babylon 文件可访问）
- **技术基线依赖**：见总纲第 2 节
- **全局规范依赖**：见总纲第 4 节（前端日志规范、文件上传校验白名单含 .babylon）

## 3. 现状

### 3.1 现有代码摸底

- 新建项目，无存量代码。M02 已提供 Babylon.js Engine/Scene 初始化基座；M06 已提供大屏画布 DOM 容器（2D 层）。
- M05 已实现 3D 编辑器场景导出（SceneSerializer → .babylon 文件 → MinIO），导出时 `mesh.metadata.id` 作为节点唯一标识（总纲第 8 节 Spike 结论：metadata 必须为 plain object）。

### 3.2 参考实现

- **参考方案**：Babylon.js 官方 `SceneLoader.ImportMesh` 加载 .babylon 文件流程；ArcRotateCamera 轨道控制
- **约束条件**：
  - 总纲第 8 节 Spike 结论 1：metadata 丢失时回退到 `mesh.name` 解析（格式 `nodeId:xxx`）
  - 总纲第 8 节 Spike 结论 2：加载后通过 `mesh.material` 访问 PBRMaterial，大屏展示 clone 原始材质作为覆盖层
  - 3D 画布 z-index 低于 2D DOM 层，全画布底层渲染

## 4. 改造点

### 4.1 数据结构变更

本模块无数据库变更，无后端 API 变更。前端数据结构定义如下。

**3D 场景配置**（与 Product-Spec 附录大屏项目 JSON 的 `scene3d` 字段一致）：

```typescript
interface Scene3DConfig {
  sceneUrl: string;              // .babylon 文件 URL（MinIO）
  initialBookmark: string;       // 初始视角书签 ID（3D 编辑器保存）
  nodeOverrides: NodeOverride[]; // 节点材质/显隐覆盖（大屏展示层）
  nodeBindings: NodeBinding[];   // 节点数据绑定/事件（M09/M11 完善，本模块预留字段）
}

interface NodeOverride {
  nodeId: string;                // 节点锚点 ID（mesh.metadata.id 或 mesh.name 解析）
  materialOverride: {
    albedoColor?: string;        // 材质颜色覆盖（hex）
    emissiveColor?: string;      // 发光颜色覆盖
    emissiveIntensity?: number;  // 发光强度覆盖
    alpha?: number;              // 透明度覆盖
  };
  visibilityOverride: boolean;   // 显隐覆盖
}
```

**节点锚点列表**（运行时解析）：

```typescript
interface NodeAnchor {
  nodeId: string;                // 节点锚点 ID
  name: string;                  // 节点显示名（3D 编辑器命名）
  mesh: AbstractMesh;            // Babylon.js mesh 引用
  hasMetadata: boolean;          // metadata 是否存在（用于异常提示）
}
```

### 4.2 API 依赖

本模块无新增后端 API。复用 M05 提供的场景文件下载能力：通过 `sceneUrl`（MinIO 文件 URL）直接由前端 `SceneLoader.ImportMesh` 加载。场景替换时由前端拦截提示，不涉及后端接口变更。

### 4.3 核心类/组件设计

**前端核心类**：

| 类名 | 类型 | 职责 |
|---|---|---|
| SceneImporter | Manager | 场景导入：从 MinIO 下载 .babylon → `SceneLoader.ImportMesh` 加载到 Babylon.js 运行时；处理加载失败/版本不兼容；场景替换提示（"替换将清除现有 3D 数据绑定和事件配置"） |
| ReadOnlySceneManager | Manager | 只读场景管理：禁用 GizmoManager（不可变换）；启用 ArcRotateCamera 视角控制（旋转/平移/缩放）；模型可点击选中（配置绑定用，通过 scene.pick 射线检测）；保存/恢复 3D 编辑器相机视角；播放漫游路径 |
| NodeAnchorResolver | Resolver | 节点锚点解析：遍历加载后的 mesh，读取 `mesh.metadata.id` 作为大屏引用标识；metadata 丢失时回退解析 `mesh.name`（格式 `nodeId:xxx`）；输出 NodeAnchor 列表 |
| MaterialOverrideManager | Manager | 材质覆盖层管理：加载后 clone 原始 PBRMaterial 作为覆盖层；事件联动修改覆盖层不破坏原始材质；支持按 nodeId 更新覆盖层颜色/透明度/发光 |

**前端组件**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| Scene3DLayer | Component | 3D 画布层组件，全画布底层渲染（z-index 低于 2D DOM 层），承载 Babylon.js canvas |
| ImportSceneButton | Component | 工具栏「导入 3D 场景」按钮，触发文件选择/URL 输入 |
| NodeAnchorList | Component | 节点锚点列表（图层树「3D 场景」节点展开内容，M08 集成） |

### 4.4 配置变更

```yaml
# 前端无需 application.yml 配置
# Babylon.js 场景加载配置：
# - SceneLoader.ImportMesh(rootUrl, sceneFilename, scene, onSuccess, onError)
# - 加载后初始化 ArcRotateCamera，读取 scene3d.initialBookmark 设置初始视角
```

### 4.5 依赖变更

```json
// package.json 确认依赖（M02 已引入）
{
  "@babylonjs/core": "7.x",
  "@babylonjs/loaders": "7.x",
  "@babylonjs/materials": "7.x"
}
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. 实现 Scene3DLayer 组件，3D 画布全画布底层渲染（z-index 低于 2D DOM 层）+ 编译验证（`npm run build`）
- [ ] 2. 实现 SceneImporter，从 MinIO URL 通过 `SceneLoader.ImportMesh` 加载 .babylon 文件 + 浏览器验证（含 M05 导出的测试场景加载成功）
- [ ] 3. 实现场景加载异常处理（加载失败提示"3D 场景加载失败：[原因]"；版本不兼容提示） + 浏览器验证
- [ ] 4. 实现场景替换流程（导入新文件提示"替换将清除现有 3D 数据绑定和事件配置，是否继续？"） + 浏览器验证
- [ ] 5. 实现 ReadOnlySceneManager：禁用 GizmoManager + 启用 ArcRotateCamera 视角控制 + 浏览器验证（可旋转/平移/缩放，不可拖拽变换模型）
- [ ] 6. 实现 ReadOnlySceneManager 模型点击选中（scene.pick 射线检测，用于配置绑定） + 浏览器验证
- [ ] 7. 实现 ReadOnlySceneManager 视角控制：默认展示 3D 编辑器保存的相机视角 + 播放漫游路径 + 浏览器验证
- [ ] 8. 实现 NodeAnchorResolver：遍历 mesh 读取 `metadata.id`，metadata 丢失回退 `mesh.name`（格式 `nodeId:xxx`）解析 + 单元测试
- [ ] 9. 实现 MaterialOverrideManager：加载后 clone 原始 PBRMaterial 作为覆盖层 + 按 nodeId 更新覆盖层（颜色/透明度/发光） + 浏览器验证（原始材质不被破坏）
- [ ] 10. 实现 useScene3DStore Pinia store（场景 URL、节点列表、材质覆盖层、视角书签） + 单元测试
- [ ] 11. 实现 ImportSceneButton 工具栏按钮 + 浏览器验证（触发导入流程）
- [ ] 12. 模型节点丢失处理：已绑定的数据/事件配置标记为"节点丢失"，Toast 提示 + 浏览器验证
- [ ] 13. 回归验证（M02 引擎基座、M06 画布功能不破坏）
- [ ] 14. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] .babylon 场景文件可从 MinIO 下载并通过 `SceneLoader.ImportMesh` 加载到 Babylon.js 运行时
- [ ] 只读展示模式生效：GizmoManager 禁用（不可变换），ArcRotateCamera 视角控制启用（可旋转/平移/缩放）
- [ ] 模型可点击选中（scene.pick 射线检测），用于配置数据绑定，但不可变换
- [ ] 节点锚点解析正确：优先读取 `mesh.metadata.id`，metadata 丢失回退 `mesh.name` 解析（格式 `nodeId:xxx`）
- [ ] 场景替换提示"替换将清除现有 3D 数据绑定和事件配置，是否继续？"
- [ ] 默认展示 3D 编辑器保存的相机视角，支持播放漫游路径
- [ ] 材质覆盖层：加载后 clone 原始 PBRMaterial，事件联动修改覆盖层不破坏原始材质
- [ ] 3D 画布 z-index 低于 2D DOM 层，全画布底层渲染，2D 组件正常叠加显示
- [ ] 场景加载失败/版本不兼容/节点丢失异常均有可读中文提示
- [ ] Scene3DConfig 结构与 Product-Spec 附录 `scene3d` 字段一致
- [ ] useScene3DStore 正确管理场景 URL、节点列表、材质覆盖层、视角书签
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 代码符合项目规范（命名、风格、TypeScript 类型安全）
- [ ] 回归验证通过（M02 引擎基座、M06 画布功能不破坏）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| .babylon 文件 metadata 丢失导致节点锚点无法解析 | 高 | NodeAnchorResolver 双路解析：优先 `mesh.metadata.id`，回退 `mesh.name`（格式 `nodeId:xxx`）；M05 导出前确保 metadata 为 plain object（总纲第 8 节 Spike 约束） |
| 材质覆盖层 clone 后事件联动修改破坏原始材质 | 高 | MaterialOverrideManager 统一管理覆盖层引用，所有运行时修改只作用于 clone 后的覆盖层；验证时对比原始材质未被修改 |
| .babylon 文件较大导致加载超时（>10s） | 中 | 加载时显示进度提示；超时提示"3D 场景加载缓慢，请检查网络或模型文件大小"（Product-Spec 功能 9 异常处理约定） |
| 场景文件版本不兼容 | 中 | 加载时校验 .babylon 文件 version 字段，不兼容提示"场景文件版本 [x.x] 不被当前大屏编辑器支持" |
| ArcRotateCamera 视角控制与 2D 组件交互冲突 | 中 | 3D 画布 z-index 低于 2D DOM 层；2D 组件 pointer-events 控制由 M06 保证不遮挡 3D 交互 |
| 漫游路径播放与视角书签切换冲突 | 低 | 播放漫游路径时禁用手动视角控制，播放结束后恢复 |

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

- 2026-xx-xx 开工。执行顺序：清单 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14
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
