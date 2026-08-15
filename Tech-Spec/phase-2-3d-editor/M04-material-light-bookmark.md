# M04 · 3D 材质/灯光/相机书签

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 2 3D 编辑器 |
| 预估人天 | 5 |
| 前置依赖 | M03（3D 模型加载与变换） |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现 3D 场景编辑器的材质编辑（PBRMaterial 属性面板）、灯光配置（HemisphericLight/DirectionalLight）、相机书签管理（保存/切换/删除）、动画路径编辑（手动关键帧生成 AnimationGroup）、视角切换（ArcRotateCamera ↔ UniversalCamera 第一人称）能力，让用户能为工业模型配置可视化表现并保存视角与漫游路径，供大屏编辑器调用。

## 2. 前置依赖

- **模块依赖**：依赖 M03（3D 模型加载与变换）已完成，模型加载、选中、节点 metadata 体系、HistoryManager 撤销重做已就绪
- **基础设施依赖**：
  - 无后端依赖（本卡为纯前端模块，无数据库/API 变更）
  - Pinia Store（3D 编辑器）已由 M03 建立并运行
- **技术基线依赖**：见总纲第 2 节（Vue 3.4.x / Babylon.js 7.x / Element Plus 2.7.x）
- **全局规范依赖**：见总纲第 4 节（日志规范、安全规范-贴图上传校验白名单含 .png/.jpg/.webp）

## 3. 现状

### 3.1 现有代码摸底

本卡为新建项目，M03 已就绪，提供以下可复用基础：

- 文件路径：`src/renderer/services/SelectionManager.ts`（M03 产出，待 M03 落地后确认实际路径）
- 关键能力：Mesh 选中、多选、HighlightLayer 高亮、节点层级进出、metadata.id 体系
- 当前行为：模型可加载、变换、选中，但无材质属性面板、无灯光配置、无视角书签、无动画路径
- 存在问题：模型表现力单一（默认材质），视角无法保存，无漫游路径能力

### 3.2 参考实现与约束

- 参考方案：Babylon.js 官方 PBRMaterial 文档、AnimationGroup 关键帧示例、ArcRotateCamera/UniversalCamera 切换示例
- 约束条件：
  - 材质属性修改必须可撤销（复用 M03 HistoryManager）
  - 相机书签随场景文件导出（见 Product-Spec 功能 1 视角书签，供 M05 导出、M09 大屏事件触发切换）
  - 动画路径 V1.0 仅手动关键帧 + 线性插值，贝塞尔后置 V2.0（见 Product-Spec 功能 1 动画路径）
  - 相机参数可配置 alpha/beta/radius/target/fov，支持限制旋转范围防止穿透地面（见 Product-Spec 功能 1 视角控制）

## 4. 改造点

### 4.1 数据模型变更

本卡为纯前端模块，无数据库变更。内存数据结构约定如下（为 M05 导出与 M09 大屏调用提供基础）：

**Bookmark 数据结构**：

```ts
// 相机书签，随场景导出，大屏编辑器可通过事件触发切换
interface CameraBookmark {
  id: string;        // UUID
  name: string;      // 书签名称，≤30 字符
  cameraType: 'arcRotate' | 'universal';
  // ArcRotateCamera 参数
  alpha: number;     // 水平旋转角（弧度）
  beta: number;      // 垂直旋转角（弧度）
  radius: number;    // 距目标距离
  target: Vector3;   // 目标点 {x, y, z}
  fov: number;       // 视场角（弧度）
  order: number;     // 排序序号
  createdAt: string; // ISO 8601
}
```

**AnimationPath 数据结构**（V1.0 手动关键帧 + 线性插值）：

```ts
interface AnimationPath {
  id: string;            // UUID
  name: string;          // 路径名称
  duration: number;      // 总时长（秒）
  loopMode: 'loop' | 'once' | 'pingPong'; // 循环/单次/往返
  keyframes: Keyframe[]; // 关键帧列表
  animationGroup?: AnimationGroup; // 生成的 Babylon.js AnimationGroup
}

interface Keyframe {
  time: number;        // 帧时间（秒，0-duration 内）
  position: Vector3;   // 相机位置
  target: Vector3;     // 相机目标
  fov: number;         // 视场角
}
```

### 4.2 API 设计

本卡为纯前端模块，无新增后端 API。

### 4.3 核心类/组件设计

**前端核心类**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| MaterialEditor | Service | PBRMaterial 属性读写、贴图上传、材质修改历史记录、实时渲染反馈 | `applyPBR(mesh, props)`、`uploadAlbedoTexture(file): Promise<Texture>`、`resetMaterial(mesh)` |
| LightManager | Service | HemisphericLight/DirectionalLight 创建与配置、灯光参数实时调整 | `setupHemisphericLight(config)`、`setupDirectionalLight(config)`、`updateLight(name, props)` |
| BookmarkManager | Service | 相机书签保存/读取/切换/删除/排序、随场景序列化 | `saveBookmark(): CameraBookmark`、`switchBookmark(id)`、`deleteBookmark(id)`、`reorder(ids)`、`getAll()` |
| AnimationPathEditor | Service | 动画路径关键帧编辑、AnimationGroup 生成、线性插值、循环/单次/往返播放 | `addKeyframe(time)`、`updateKeyframe(id, props)`、`generateAnimationGroup()`、`play(loopMode)`、`stop()` |

**前端组件**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| MaterialPanel | Component | PBRMaterial 属性表单（albedoColor 取色器/metallic 滑块/roughness 滑块/alpha 滑块/emissiveColor 取色器/emissiveIntensity 滑块/albedoTexture 上传） |
| LightPanel | Component | 灯光配置表单（HemisphericLight 天空色/地面色/强度、DirectionalLight 颜色/强度/方向） |
| BookmarkPanel | Component | 书签列表（命名/排序/一键切换/删除） |
| AnimationPathPanel | Component | 时间轴 UI、关键帧添加/编辑/删除、播放模式选择、预览播放 |
| CameraSwitcher | Component | ArcRotateCamera ↔ UniversalCamera 视角切换按钮 |

### 4.4 配置变更

```ts
// src/renderer/config/editor3d.ts 新增配置（在 M03 配置基础上追加）
export const EDITOR_3D_CONFIG = {
  // ...M03 配置
  material: {
    metallicMin: 0,
    metallicMax: 1,
    roughnessMin: 0,
    roughnessMax: 1,
    alphaMin: 0,
    alphaMax: 1,
    textureMaxSize: 4096,       // 贴图最大 4K
    textureFormats: ['jpeg', 'jpg', 'png', 'webp'],
  },
  light: {
    intensityMin: 0,
    intensityMax: 10,
    defaultHemispheric: { intensity: 1.0 },
    defaultDirectional: { intensity: 0.8, direction: { x: -1, y: -2, z: -1 } },
  },
  bookmark: {
    maxCount: 50,             // 书签上限
    nameMaxLength: 30,
  },
  animationPath: {
    keyframeMaxCount: 100,     // 单路径关键帧上限
    durationMax: 300,          // 最大时长 5 分钟
    interpolation: 'linear',   // V1.0 线性插值（V2.0 贝塞尔）
  },
  camera: {
    switchSmoothDuration: 500, // 视角切换过渡时长 ms
    arcRotateLimit: { betaMin: 0.1, betaMax: Math.PI / 2 - 0.1 }, // 防止穿透地面
  },
};
```

### 4.5 依赖变更

无新增依赖。Babylon.js 核心包由 M02 已引入。

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. MaterialEditor 类实现：PBRMaterial 读写 albedoColor/metallic(0-1)/roughness(0-1)/alpha(0-1)/emissiveColor/emissiveIntensity + 实时渲染反馈 + 材质修改写入 HistoryManager + 编译验证（`pnpm build`）
- [ ] 2. albedoTexture 漫反射贴图上传：文件校验（格式 jpeg/png/webp、≤4K）+ Texture 加载绑定 + 运行验证（上传贴图后模型显示贴图）
- [ ] 3. MaterialPanel 组件实现：属性表单（取色器/滑块/上传）+ 值超范围自动修正并 Toast 提示 + 运行验证（调整金属度/粗糙度实时反馈）
- [ ] 4. LightManager 类实现：HemisphericLight（天空色/地面色/强度）+ DirectionalLight（颜色/强度/方向）创建与配置 + 编译验证
- [ ] 5. LightPanel 组件实现：灯光配置表单 + 实时调整反馈 + 运行验证（调整方向观察阴影变化）
- [ ] 6. BookmarkManager 类实现：保存当前 ArcRotateCamera 的 alpha/beta/radius/target/fov + 列表管理（命名/排序/切换/删除）+ 运行验证
- [ ] 7. 书签随场景序列化约定验证：确保 BookmarkManager 数据可被 M05 SceneSerializer 导出 + 运行验证（console 打印书签数据结构）
- [ ] 8. AnimationPathEditor 类实现：时间轴 UI + 手动打关键帧（position/target/fov）+ 运行验证
- [ ] 9. AnimationGroup 生成 + 线性插值：关键帧生成 Babylon.js AnimationGroup + 线性插值 + 编译验证
- [ ] 10. 路径播放模式：循环/单次/往返三种模式 + 预览播放 + 运行验证（三种模式播放行为正确）
- [ ] 11. 相机视角切换：ArcRotateCamera ↔ UniversalCamera（第一人称 WASD+鼠标环视）+ 平滑过渡 + 运行验证
- [ ] 12. ArcRotateCamera 旋转范围限制：betaMin/betaMax 防止穿透地面 + 运行验证（旋转到底部不穿透）
- [ ] 13. 回归验证：M03 模型加载/变换/选中/历史撤销重做不破坏
- [ ] 14. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] PBRMaterial 属性面板可配置 albedoColor/metallic(0-1)/roughness(0-1)/alpha(0-1)/emissiveColor/emissiveIntensity/albedoTexture
- [ ] 漫反射贴图上传校验格式（jpeg/png/webp）与尺寸（≤4K）
- [ ] 输入值超范围自动修正并 Toast 提示
- [ ] 材质修改可撤销（HistoryManager）
- [ ] HemisphericLight（天空色/地面色/强度）、DirectionalLight（颜色/强度/方向）可配置且实时反馈
- [ ] 相机书签可保存 alpha/beta/radius/target/fov，可命名/排序/切换/删除
- [ ] 动画路径可手动打关键帧，生成 AnimationGroup，线性插值正确
- [ ] 循环/单次/往返三种播放模式行为正确
- [ ] ArcRotateCamera ↔ UniversalCamera 可切换，第一人称支持 WASD+鼠标环视
- [ ] ArcRotateCamera 旋转范围限制防止穿透地面
- [ ] 代码符合项目规范（Vue3 Composition API + TS）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 视角切换 ArcRotate ↔ Universal 相机参数不兼容导致跳变 | 中 | 切换时提取当前相机 target/position 互转，启用 cameraSwitchSmoothDuration 平滑过渡 |
| 动画路径关键帧线性插值在视角大幅变化时出现"穿模" | 中 | V1.0 接受线性插值限制，V2.0 引入贝塞尔曲线插值优化（已记录为后置项） |
| 书签数据未随场景序列化导出导致大屏无法调用 | 高 | M04 定义 BookmarkManager 数据结构为 plain object，M05 导出前校验；本卡清单第 7 项预验证序列化兼容性 |
| 材质修改频率高导致 HistoryManager 栈被快速填满 | 中 | 表单"change"事件防抖（300ms）后入栈，避免滑块拖动产生大量历史记录 |
| 贴图上传后内存占用过高（4K 贴图 × 多模型） | 中 | 贴图加载后自动生成 mipmap，监控内存；超阈值提示用户降低贴图精度 |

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

- 2026-xx-xx 开工。执行顺序：MaterialEditor → 贴图上传 → MaterialPanel → LightManager → LightPanel → BookmarkManager → 书签序列化验证 → AnimationPathEditor 关键帧 → AnimationGroup 生成 → 路径播放 → 视角切换 → 相机范围限制 → 回归验证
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
