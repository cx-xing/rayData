# M02 · Babylon.js 引擎基座

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 1 基础 |
| 预估人天 | 4 |
| 前置依赖 | M01 |
| 状态 | ⬜ 未开始 / 🟨 进行中 / 🟩 已完成 / 🟥 阻塞 / ⏸ 暂停 |

## 1. 目标

封装 Babylon.js 7.x 引擎基座类与 Vue3 适配层，提供 Engine 初始化、Scene 创建、渲染循环、相机系统、光照基线、HighlightLayer 高亮管理、WebGL 上下文丢失恢复等能力，并通过 `BabylonCanvas.vue` 组件与 `useBabylonEngine` composable 暴露给后续模块（M03 模型加载、M04 材质灯光、M07 大屏 3D 展示）使用。

## 2. 前置依赖

- **模块依赖**：M01（项目脚手架与基础设施）已完成 —— 需要前端工程、依赖管理、路由与组件框架就绪
- **基础设施依赖**：
  - 前端 Vite 工程可运行（`npm run dev` 启动成功）
  - 浏览器支持 WebGL 2.0（Chrome 90+ / Edge 90+ / Firefox 88+）
- **技术基线依赖**：见总纲第 2 节，Babylon.js 7.x，按需引入 `@babylonjs/core` / `@babylonjs/loaders` / `@babylonjs/materials`
- **全局规范依赖**：见总纲第 4 节（日志规范、错误码体系，本卡为纯前端模块，仅引用前端日志规范）

## 3. 现状

### 3.1 现有代码摸底

本卡为前端纯新建模块，无存量代码。M01 已建立前端工程，本卡在 `src/` 下新增 Babylon.js 相关目录与文件。

### 3.2 参考实现

- Babylon.js 官方文档 `https://doc.babylonjs.com/`
- Babylon.js Playground `https://playground.babylonjs.com/`
- Vue3 + Babylon.js 集成参考：在 `onMounted` 中初始化 Engine，`onUnmounted` 中 dispose，避免 SSR 与生命周期错乱
- 约束：按需引入减小包体积，禁止整包 `import * as BABYLON from '@babylonjs/core'`

## 4. 改造点

### 4.1 数据模型变更

无。本卡为纯前端模块，不涉及数据库表结构变更。

### 4.2 API 设计

无。本卡为纯前端模块，不涉及后端 API 变更。后续 M03 模型加载会使用 M01 已定义的 `GET /api/v1/scenes/{id}` 下载 .babylon 文件，但不在本卡实现。

### 4.3 核心类/组件设计

**前端**：

| 类/组件名 | 类型 | 职责 |
|---|---|---|
| BabylonEngine | Class | 引擎管理：Engine 初始化、Scene 创建、runRenderLoop、resize、dispose、WebGL 上下文丢失处理 |
| CameraController | Class | 相机管理：ArcRotateCamera 默认配置与切换 UniversalCamera 第一人称 |
| HighlightManager | Class | 高亮管理：HighlightLayer 实例托管、模型选中轮廓线 |
| LightSetup | Function/Module | 光照基线：HemisphericLight + DirectionalLight + 默认阴影 |
| BabylonCanvas.vue | Component | canvas 元素 + 引擎初始化 + onMounted/onUnmounted 生命周期 |
| useBabylonEngine | Composable | 提供 engine/scene/camera 的响应式引用，供子组件消费 |

**BabylonEngine 关键方法签名**：

```ts
class BabylonEngine {
  engine: Engine;
  scene: Scene;
  cameraController: CameraController;
  highlightManager: HighlightManager;

  constructor(canvas: HTMLCanvasElement, options?: EngineOptions);
  initScene(): void;                       // 创建 Scene + 配置性能 + 光照 + 相机 + 高亮
  startRenderLoop(): void;                 // 启动 runRenderLoop
  stopRenderLoop(): void;                 // 停止
  resize(): void;                          // 适配 canvas 尺寸
  dispose(): void;                         // 释放 engine/scene，避免内存泄漏
  setupContextLostHandler(): void;         // 监听 engine.onContextLostAndRestored
}
```

**CameraController 关键方法签名**：

```ts
class CameraController {
  scene: Scene;
  current: ArcRotateCamera | UniversalCamera;
  type: 'arcRotate' | 'universal';

  constructor(scene: Scene, canvas: HTMLCanvasElement);
  setupArcRotate(config?: { alpha: number; beta: number; radius: number; target: Vector3; fov: number; lowerBetaLimit?: number; upperBetaLimit?: number }): ArcRotateCamera;
  setupUniversal(): UniversalCamera;        // WASD + 鼠标环视
  switchTo(type: 'arcRotate' | 'universal'): void;
  attachControl(): void;
  detachControl(): void;
}
```

**HighlightManager 关键方法签名**：

```ts
class HighlightManager {
  layer: HighlightLayer;

  constructor(scene: Scene);
  highlight(mesh: Mesh, color?: Color3): void;   // 默认 #1890FF
  unhighlight(mesh: Mesh): void;
  clear(): void;
}
```

**性能配置基线**（在 `initScene()` 内）：

```ts
scene.useRightHandedSystem = false;
scene.clearColor = new Color4(0.1, 0.1, 0.12, 1);   // 深色背景
engine.setHardwareScalingLevel(1);                    // 默认 1，性能不足时可提高
```

**光照基线**（`LightSetup`）：

```ts
const hemi = new HemisphericLight('hemi', new Vector3(0, 1, 0), scene);
hemi.intensity = 0.6;
hemi.diffuse = new Color3(1, 1, 1);
hemi.groundColor = new Color3(0.3, 0.3, 0.3);

const dir = new DirectionalLight('dir', new Vector3(-1, -2, -1), scene);
dir.intensity = 0.8;
dir.diffuse = new Color3(1, 1, 1);
dir.position = new Vector3(50, 100, 50);
```

**BabylonCanvas.vue 模板**（关键骨架）：

```vue
<template>
  <canvas ref="canvasRef" class="babylon-canvas" />
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { BabylonEngine } from '@/babylon/BabylonEngine';

const canvasRef = ref<HTMLCanvasElement | null>(null);
let engine: BabylonEngine | null = null;

onMounted(() => {
  if (!canvasRef.value) return;
  engine = new BabylonEngine(canvasRef.value);
  engine.initScene();
  engine.startRenderLoop();
  // resize 监听
  window.addEventListener('resize', onResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', onResize);
  engine?.dispose();
  engine = null;
});

function onResize() {
  engine?.resize();
}
</script>
```

**useBabylonEngine composable**（关键骨架）：

```ts
import { ref, shallowRef } from 'vue';
import type { Engine, Scene, Camera } from '@babylonjs/core';

const engine = shallowRef<Engine | null>(null);
const scene = shallowRef<Scene | null>(null);
const camera = shallowRef<Camera | null>(null);

export function useBabylonEngine() {
  return { engine, scene, camera };
}

// 由 BabylonCanvas.vue 在 onMounted 后写入响应式引用，供子组件消费
```

**目录结构**：

```
src/
└── babylon/
    ├── BabylonEngine.ts
    ├── CameraController.ts
    ├── HighlightManager.ts
    ├── LightSetup.ts
    └── types.ts          # 公共类型定义
src/
└── components/
    └── babylon/
        └── BabylonCanvas.vue
src/
└── composables/
    └── useBabylonEngine.ts
```

### 4.4 配置变更

无新增 application.yml 配置（后端无关）。前端 `vite.config.ts` 需确认按需引入策略不触发 tree-shaking 失败：

```ts
// vite.config.ts optimizeDeps 可选预构建
optimizeDeps: {
  include: [
    '@babylonjs/core',
    '@babylonjs/loaders',
    '@babylonjs/materials'
  ]
}
```

### 4.5 依赖变更

**前端**（`package.json` 新增 Babylon.js 依赖）：
```json
{
  "dependencies": {
    "@babylonjs/core": "7.x",
    "@babylonjs/loaders": "7.x",
    "@babylonjs/materials": "7.x"
  }
}
```

按需引入示例（避免整包）：
```ts
import { Engine } from '@babylonjs/core/Engines/engine';
import { Scene } from '@babylonjs/core/scene';
import { ArcRotateCamera } from '@babylonjs/core/Cameras/arcRotateCamera';
import { UniversalCamera } from '@babylonjs/core/Cameras/universalCamera';
import { HemisphericLight } from '@babylonjs/core/Lights/hemisphericLight';
import { DirectionalLight } from '@babylonjs/core/Lights/directionalLight';
import { HighlightLayer } from '@babylonjs/core/Layers/highlightLayer';
import { Vector3, Color3, Color4 } from '@babylonjs/core/Maths/math';
import { Mesh } from '@babylonjs/core/Meshes/mesh';
import { SceneLoader } from '@babylonjs/core/Loading/sceneLoader';
import '@babylonjs/loaders';                 // 注册 glTF/.babylon 加载器
import { PBRMaterial } from '@babylonjs/core/Materials/PBR/pbrMaterial';
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。验证方式与结果写入第 8 节执行日志。

- [ ] 1. 安装 Babylon.js 依赖（`@babylonjs/core` / `@babylonjs/loaders` / `@babylonjs/materials` 7.x），验证 `npm ls @babylonjs/core` 版本正确
- [ ] 2. 创建 `src/babylon/` 目录与 `BabylonEngine.ts` 骨架类（Engine 初始化 + Scene 创建），验证 `npm run build` 类型检查通过
- [ ] 3. 在 `BabylonEngine.initScene()` 内实现性能配置（`useRightHandedSystem` / `clearColor` / `setHardwareScalingLevel`），验证浏览器控制台无报错
- [ ] 4. 实现 `LightSetup.ts`（HemisphericLight + DirectionalLight 基线），验证渲染画面有光照效果
- [ ] 5. 实现 `CameraController.ts`：ArcRotateCamera 默认配置（alpha/beta/radius/target/fov 可配 + lowerBetaLimit/upperBetaLimit 防穿透地面），验证鼠标旋转/平移/缩放可用
- [ ] 6. 在 `CameraController` 内实现 UniversalCamera 第一人称切换（WASD + 鼠标环视），验证 `switchTo('universal')` 后 WASD 可移动
- [ ] 7. 实现 `HighlightManager.ts`（HighlightLayer 实例 + 高亮/取消高亮），验证临时 mesh 高亮显示蓝色轮廓线 #1890FF
- [ ] 8. 在 `BabylonEngine` 内实现 `startRenderLoop` / `stopRenderLoop` / `resize` / `dispose`，验证 runRenderLoop 启动与停止
- [ ] 9. 实现 `setupContextLostHandler`：监听 `engine.onContextLostAndRestored`，验证模拟上下文丢失后可恢复（chrome://gpu 触发或代码触发）
- [ ] 10. 实现 `BabylonCanvas.vue` 组件（canvas 元素 + onMounted 初始化 + onUnmounted dispose + resize 监听），验证组件挂载/卸载无内存泄漏（Chrome DevTools Memory）
- [ ] 11. 实现 `useBabylonEngine` composable，验证子组件可通过响应式引用拿到 engine/scene/camera
- [ ] 12. 在 M01 的 Editor3DView.vue 占位页内挂载 BabylonCanvas.vue，验证浏览器访问 `/3d-editor/test` 显示一个空场景（深色背景 + 光照 + 默认相机）
- [ ] 13. 单元测试覆盖核心类（BabylonEngine、CameraController、HighlightManager），覆盖率 ≥ 80%
- [ ] 14. 回归验证：M01 脚手架功能不破坏（首页/登录/大屏编辑器占位路由可访问）
- [ ] 15. 在第 8 节执行日志记录实测结论，将看板状态改为 🟩

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] Babylon.js 7.x 依赖正确安装，按需引入（不使用整包 `import * as BABYLON`）
- [ ] BabylonEngine 类提供 Engine/Scene 初始化、runRenderLoop、resize、dispose 完整生命周期
- [ ] CameraController 支持 ArcRotateCamera（默认，alpha/beta/radius/target/fov 可配 + 旋转范围限制）与 UniversalCamera（WASD + 鼠标）切换
- [ ] LightSetup 提供环境光 + 平行光基线，渲染画面有可见光照
- [ ] HighlightManager 支持高亮/取消高亮，默认颜色 #1890FF
- [ ] 性能配置（`useRightHandedSystem=false` / `clearColor` / `setHardwareScalingLevel`）生效
- [ ] WebGL 上下文丢失事件可监听并恢复
- [ ] BabylonCanvas.vue 在 onMounted 初始化、onUnmounted 释放，无内存泄漏
- [ ] useBabylonEngine composable 提供响应式 engine/scene/camera 引用
- [ ] Editor3DView 占位页可挂载 BabylonCanvas.vue 并显示空场景
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 回归验证通过（M01 脚手架功能不破坏）
- [ ] 代码符合项目规范（命名、风格、注释、按需引入）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| Babylon.js 整包引入导致前端 bundle 过大（>5MB） | 高 | 严格按需引入 `@babylonjs/core/Engines/engine` 等子路径，配合 vite tree-shaking；首屏仅加载 Engine/Scene，glTF/.babylon 加载器在 M03 使用时再注册 |
| WebGL 2.0 在部分核显或国产化系统不可用 | 中 | 在 BabylonCanvas.vue 初始化前调用 `Engine.IsSupported` 检测，不支持时 Toast 提示"显卡不支持 WebGL 2.0" |
| Engine 上下文丢失后 scene 状态丢失 | 中 | 监听 `engine.onContextLostAndRestored`，恢复后重新 setup scene（不重载模型）；如失败提示用户刷新 |
| Vue3 ref 持有 Engine 实例导致响应式开销 | 低 | 使用 `shallowRef` 包装 Engine/Scene/Camera，避免深度响应式追踪 |
| 按需引入路径在不同 Babylon.js 版本之间变化 | 低 | 锁定 `@babylonjs/core@7.x` 主版本，升级前在 Playground 验证引入路径 |
| WASD 键盘事件与浏览器默认快捷键冲突 | 低 | UniversalCamera 仅在 canvas focus 时启用键盘监听，blur 时 detachControl |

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

- 2026-xx-xx 开工。执行顺序：清单 1→2→3→...→15
- 2026-xx-xx 清单 1 完成：Babylon.js 依赖安装（验证：`npm ls @babylonjs/core` 显示 7.x）
- 2026-xx-xx 清单 5 完成：ArcRotateCamera 默认配置（验证：鼠标左键旋转/右键平移/滚轮缩放可用，beta 限制防穿透）
- 2026-xx-xx 清单 7 完成：HighlightManager（验证：临时 mesh 显示蓝色 #1890FF 轮廓线）
- 2026-xx-xx 清单 9 完成：WebGL 上下文丢失处理（验证：模拟上下文丢失后可恢复）
- 2026-xx-xx 清单 12 完成：Editor3DView 占位页挂载（验证：`/3d-editor/test` 显示空场景，深色背景 + 光照）
- 2026-xx-xx 发现文档与代码差异：...（已回写到第 7.2 节，并更新第 4 节/第 5 节）
- 2026-xx-xx 阻塞：...（已记录到第 7.3 节，状态转 🟥）
- 2026-xx-xx 阻塞解除：...（状态恢复 🟨）
- 2026-xx-xx 模块卡验收：...（验收标准 X/X 通过，回归验证通过，看板转 🟩）
