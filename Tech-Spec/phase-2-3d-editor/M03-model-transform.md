# M03 · 3D 模型加载与变换

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 2 3D 编辑器 |
| 预估人天 | 6 |
| 前置依赖 | M02（Babylon.js 引擎基座） |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现 3D 场景编辑器的模型加载、变换手柄、选中高亮、模型层级与节点标识、模型编辑操作（复制/粘贴/删除/撤销重做/多选）能力，让用户能在编辑器中加载 glTF/GLB 工业模型并完成摆放、变换、组织，为后续材质编辑与场景导出提供可操作的节点树。

## 2. 前置依赖

- **模块依赖**：依赖 M02（Babylon.js 引擎基座）已完成，Engine/Scene/ArcRotateCamera/UniversalCamera/HighlightLayer 已初始化并可运行
- **基础设施依赖**：
  - 无后端依赖（本卡为纯前端模块，无数据库/API 变更）
  - 本地 IndexedDB（Dexie）草稿能力就绪（M01 提供）
- **技术基线依赖**：见总纲第 2 节（Vue 3.4.x / Babylon.js 7.x / @babylonjs/core + @babylonjs/loaders + @babylonjs/materials / Pinia 2.1.x / Element Plus 2.7.x）
- **全局规范依赖**：见总纲第 4 节（日志规范、安全规范-文件上传校验白名单含 .gltf/.glb）

## 3. 现状

### 3.1 现有代码摸底

本卡为新建项目，M02 引擎基座已就绪，提供以下可复用基础：

- 文件路径：`src/renderer/engine/EngineService.ts`（M02 产出，待 M02 落地后确认实际路径）
- 关键能力：`Engine` 实例、`Scene` 实例、`ArcRotateCamera`/`UniversalCamera`、`HighlightLayer`
- 当前行为：引擎初始化完成后渲染空场景，相机可旋转/平移/缩放，无模型加载与交互能力
- 存在问题：无模型加载、无变换手柄、无选中高亮、无编辑历史

### 3.2 参考实现与约束

- 参考方案：Babylon.js 官方 Playground 的 GizmoManager、HighlightLayer、SceneLoader.ImportMesh 示例
- 约束条件：
  - glTF/GLB 单文件 ≤ 50MB，单场景模型数 ≤ 200（见 Product-Spec 功能 1）
  - metadata 必须为 plain object，不能含函数/循环引用（见总纲第 8 节 Spike 风险 1 结论）
  - 撤销/重做历史栈深度 50（见 Product-Spec 功能 1 模型编辑操作）

## 4. 改造点

### 4.1 数据模型变更

本卡为纯前端模块，无数据库变更。场景内存数据结构约定如下（为 M05 导出与 M07/M09 节点引用提供基础）：

**mesh.metadata 结构规范**（plain object，导出/加载必须保持）：

```ts
// 每个 mesh/mesh 子节点挂载的 metadata，作为大屏绑定引用标识
interface MeshMetadata {
  id: string;    // UUID，唯一标识，大屏编辑器通过此 id 引用节点
  name: string;  // 用户可读名称，支持中文，≤30 字符
  type?: string; // 节点类型标记（model/group/part），可选
}
```

> 约束：`mesh.metadata` 必须是 plain object（不能含函数/循环引用），否则 SceneSerializer 序列化时丢失（见总纲风险 1）。

**前端 Pinia Store 数据结构**（3D 编辑器独立 store）：

```ts
interface EditorState3D {
  selectedMeshes: Mesh[];           // 当前选中节点（支持多选）
  currentTransformMode: 'move' | 'rotate' | 'scale'; // W/E/R 当前模式
  snapEnabled: boolean;             // 吸附开关
  snapConfig: { move: number; rotate: number; scale: number }; // 吸附步长
  historyStack: HistoryRecord[];    // 撤销栈，深度 50
  redoStack: HistoryRecord[];       // 重做栈
  activeLevel: AbstractMesh | null; // 当前所在层级（双击进入子层级）
}
```

### 4.2 API 设计

本卡为纯前端模块，无新增后端 API。

### 4.3 核心类/组件设计

**前端核心类**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| ModelLoader | Service | glTF/GLB 模型加载、尺寸/数量校验、异常处理 | `loadFromFile(file): Promise<Mesh[]>`、`loadFromUrl(url): Promise<Mesh[]>`、`validateSize(file): boolean`、`validateCount(): boolean` |
| TransformManager | Service | GizmoManager 变换手柄管理、W/E/R 模式切换、scaleRatio 自适应、吸附模式 | `initGizmoManager()`、`setMode(mode)`、`enableSnap(config)`、`updateScaleRatio()`、`attachToMesh(mesh)`、`detach()` |
| SelectionManager | Service | 选中/多选管理、HighlightLayer 高亮、包围盒计算、层级进出 | `select(mesh)`、`multiSelect(mesh)`、`deselectAll()`、`highlight(mesh)`、`enterLevel(mesh)`、`exitLevel()` |
| HistoryManager | Service | 撤销/重做历史栈、批量操作记录、栈深度 50 限制 | `push(record)`、`undo()`、`redo()`、`canUndo()`、`canRedo()` |

**前端组件**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| ModelImporterPanel | Component | 模型文件上传入口、拖拽上传、加载进度反馈 |
| TransformToolbar | Component | W/E/R 模式切换按钮、吸附开关、吸附步长配置 |
| HierarchyPanel | Component | 模型层级树展示、双击进入子层级、节点重命名 |
| EditorCanvas3D | Page | 3D 编辑器主画布，承载 Engine/Scene 与交互事件 |

### 4.4 配置变更

```ts
// src/renderer/config/editor3d.ts 新增配置
export const EDITOR_3D_CONFIG = {
  model: {
    maxFileSize: 50 * 1024 * 1024, // 50MB
    maxSceneModelCount: 200,       // 单场景模型数上限
  },
  transform: {
    defaultMode: 'move' as const,
    scaleRatioMin: 0.5,
    scaleRatioMax: 2.0,
  },
  snap: {
    moveStep: 0.1,   // 移动吸附 0.1m
    rotateStep: 5,   // 旋转吸附 5°
    scaleStep: 0.1,  // 缩放吸附 0.1
  },
  highlight: {
    color: '#1890FF',       // 选中高亮颜色
    outlineWidth: 0.005,    // 包围盒轮廓线宽度
  },
  history: {
    maxStackDepth: 50,      // 历史栈深度
  },
  copyOffset: { x: 0.5, y: 0, z: 0.5 }, // 粘贴偏移
};
```

### 4.5 依赖变更

无新增依赖。Babylon.js 核心包（@babylonjs/core、@babylonjs/loaders、@babylonjs/materials）由 M02 已引入。

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. ModelLoader 类实现：SceneLoader.ImportMesh 封装 + 50MB/200 模型校验 + metadata.id(UUID) 挂载 + 加载进度回调 + 异常处理（格式错误/文件损坏 Toast 不阻断其他模型）+ 编译验证（`pnpm build`）
- [ ] 2. WebGL 上下文丢失处理：监听 `engine.onContextLostAndRestored`，自动尝试恢复，失败提示刷新页面 + 运行验证（手动触发上下文丢失测试）
- [ ] 3. TransformManager 类实现：GizmoManager 初始化 + W/E/R 模式切换（快捷键监听）+ attachToMesh/detach + 编译验证
- [ ] 4. scaleRatio 相机距离自适应：监听相机 radius 变化动态调整 GizmoManager.scaleRatio + 运行验证（缩放视角观察手柄大小变化）
- [ ] 5. 吸附模式（Snap）实现：move 0.1m / rotate 5° / scale 0.1 步长吸附 + UI 开关 + 运行验证（开启吸附后变换值跳变正确）
- [ ] 6. SelectionManager 类实现：单击选中、Shift+点击多选、HighlightLayer 高亮（#1890FF）+ 多选各自包围盒 + 运行验证
- [ ] 7. 模型层级实现：双击进入子层级、Esc 返回上一级、子节点单独选中命名 + 运行验证（厂房→设备→部件层级进出）
- [ ] 8. 节点 ID 标识验证：确保 mesh.metadata = { id: UUID, name } 为 plain object + 运行验证（console 打印 metadata 结构）
- [ ] 9. 复制/粘贴实现：Ctrl+C/V 偏移 (0.5,0,0.5) 粘贴 + 运行验证
- [ ] 10. 原位复制（Ctrl+D）+ 删除（Delete）实现：含被事件引用时的删除确认提示 + 运行验证
- [ ] 11. HistoryManager 类实现：撤销/重做（Ctrl+Z/Y）+ 历史栈深度 50 + 批量操作（多选批量属性修改）一次性撤销 + 运行验证
- [ ] 12. 回归验证：M02 引擎基座功能不破坏（相机旋转/平移/缩放正常、空场景渲染正常）
- [ ] 13. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] glTF/GLB 模型可加载到场景，单文件 >50MB 阻断并提示，单场景 >200 模型阻断
- [ ] W/E/R 可切换移动/旋转/缩放手柄，手柄大小随相机距离自适应
- [ ] 吸附模式步长正确（移动 0.1m / 旋转 5° / 缩放 0.1）
- [ ] 选中模型显示 #1890FF 包围盒高亮，多选各自包围盒
- [ ] 双击进入子层级、Esc 返回，子节点可单独选中命名
- [ ] mesh.metadata 为 plain object 且含 id(UUID)/name
- [ ] 复制/粘贴偏移 (0.5,0,0.5)、原位复制、删除均可用
- [ ] 撤销/重做历史栈深度 50，批量操作可一次性撤销
- [ ] 模型加载失败/超尺寸/WebGL 上下文丢失异常有中文 Toast 提示，不崩溃画布
- [ ] 代码符合项目规范（Vue3 Composition API + TS + 命名风格）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| mesh.metadata 非 plain object 导致 SceneSerializer 序列化丢失（见总纲风险 1） | 高 | M03 挂载 metadata 时严格使用 plain object，不得挂载类实例或函数；M05 导出前二次校验 |
| 单场景 200 模型加载后帧率下降 | 中 | 监控 FPS，引入 freezeWorldMatrix/instanced mesh 优化（若低于 30fps 触发性能优化任务） |
| GizmoManager scaleRatio 自适应公式不准导致手柄过大/过小 | 中 | 基于 camera.radius 线性映射，提供 scaleRatioMin/Max 钳制 |
| 双击进入子层级与单击选中事件冲突 | 中 | 区分 click/dblclick 事件时间阈值（250ms），dblclick 优先 |
| 撤销栈批量操作记录粒度过大导致中间状态丢失 | 低 | 批量操作（多选属性修改）合并为一条 HistoryRecord，记录前后状态快照 |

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

- 2026-xx-xx 开工。执行顺序：ModelLoader → WebGL 上下文处理 → TransformManager → scaleRatio 自适应 → 吸附模式 → SelectionManager → 模型层级 → 节点 ID 验证 → 复制粘贴 → 原位复制/删除 → HistoryManager → 回归验证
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
