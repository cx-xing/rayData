# M06 · 大屏画布与 2D 组件库

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 3 大屏核心 |
| 预估人天 | 6 |
| 前置依赖 | M01 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现大屏编辑器画布容器与 2D 组件库，提供 ECharts 图表、文本、图片、视频、装饰件等 2D 组件的注册、渲染与属性配置能力，以 DOM 绝对定位方式叠加在 3D WebGL 层之上，构成大屏界面。本模块为纯前端模块，无数据库/API 变更。

## 2. 前置依赖

- **模块依赖**：依赖 M01（项目脚手架与基础设施）已完成，提供路由结构、Pinia 基础封装、Element Plus 集成、Vite 构建基线
- **基础设施依赖**：
  - Vite 5.x 构建链就绪（见总纲第 2 节技术栈基线）
  - ECharts 5.5.x、Element Plus 2.7.x、Pinia 2.1.x 已纳入依赖
- **技术基线依赖**：见总纲第 2 节
- **全局规范依赖**：见总纲第 4 节（前端日志规范：开发模式 console，生产模式上报后端）

## 3. 现状

### 3.1 现有代码摸底

- 新建项目，无存量代码。M01 脚手架已提供 `/dashboard/:projectId` 路由占位与基础布局骨架。

### 3.2 参考实现

- **参考方案**：DataV/GoView 的 DOM 绝对定位画布 + ECharts 组件模式；ECharts 官方 `echarts.init(dom)` + `setOption(option)` 渲染流程
- **约束条件**：
  - 2D DOM 层 z-index 必须始终高于 3D WebGL 层（M07 提供）
  - 2D 组件默认 `pointer-events: none`，仅组件本体容器 `pointer-events: auto`，避免遮挡 3D 交互
  - ECharts 实例需随组件销毁调用 `dispose()`，避免内存泄漏

## 4. 改造点

### 4.1 数据结构变更

本模块无数据库变更，无后端 API 变更。前端数据结构定义如下。

**2D 组件配置 JSON 结构**（与 Product-Spec 附录大屏项目 JSON 的 `nodes2d[]` 元素一致）：

```typescript
interface ComponentNode {
  id: string;              // 组件唯一 ID（uuid）
  type: ComponentType;     // 组件类型枚举
  name: string;            // 组件名称（≤30 字符）
  position: { x: number; y: number };  // 画布坐标（px，基准 1920x1080）
  size: { w: number; h: number };       // 尺寸（px）
  rotation: number;        // 旋转角度（度，0-360）
  opacity: number;         // 透明度（0-100）
  locked: boolean;         // 锁定状态
  visible: boolean;        // 显隐状态
  style: Record<string, any>;          // 样式配置（ECharts option / 文本样式 / 图片 src 等）
  dataBinding: Record<string, any>;    // 数据绑定配置（M11 完善，本模块预留字段）
  events: any[];           // 事件配置（M09 完善，本模块预留字段）
  zIndex: number;          // 渲染层级（图层树排序依据）
}

type ComponentType =
  | 'chart-bar' | 'chart-line' | 'chart-pie'
  | 'chart-gauge' | 'chart-radar' | 'chart-funnel'
  | 'text' | 'image' | 'video'
  | 'decoration-border' | 'timer' | 'carousel-table';
```

**画布配置**：

```typescript
interface CanvasConfig {
  width: number;           // 画布宽度（基准 1920）
  height: number;          // 画布高度（基准 1080）
  background: string;      // 背景色/背景图 URL
  grid: boolean;           // 是否显示网格
  resolutionPreset: '1920x1080' | '2560x1440' | '3840x2160';  // 分辨率预设
}
```

### 4.2 API 依赖

本模块无新增后端 API。复用 M01 提供的前端路由与 Pinia 基础封装。数据绑定（`dataBinding`）与事件（`events`）字段在本模块仅预留结构，实际数据源接入与事件联动由 M11/M09 实现。

### 4.3 核心类/组件设计

**前端核心类**：

| 类名 | 类型 | 职责 |
|---|---|---|
| CanvasManager | Manager | 画布管理：初始化画布容器、分辨率缩放、网格渲染、背景配置；维护画布坐标系与屏幕坐标系的换算 |
| ComponentRegistry | Registry | 组件注册表：注册各类型 2D 组件的元信息（type → 工厂函数、默认配置、属性面板 schema）；供物料面板与画布渲染调用 |
| EChartsComponent | Component | ECharts 图表组件封装：`echarts.init(dom)`、`setOption(option)`、resize 监听（ResizeObserver）、`dispose()` 生命周期管理、5 套预设主题切换 |
| PropertyPanel | Component | 属性面板：基础属性表单 + 样式属性表单（ECharts option 折叠分组：标题/图例/坐标轴/系列/动画） |

**前端组件**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| DashboardCanvas | Page | 大屏画布容器组件，承载 2D DOM 层与 3D 层（3D 层占位由 M07 填充） |
| ComponentRenderer | Component | 通用组件渲染器，按 type 分发到具体组件 |
| TextComponent | Component | 富文本组件（基于 contenteditable / Element Plus 富文本） |
| ImageComponent | Component | 图片组件（JPG/PNG/SVG/WebP，加载失败显示占位图） |
| VideoComponent | Component | 视频组件（MP4/HLS，加载失败显示封面） |
| DecorationBorder | Component | 装饰边框组件（SVG 边框素材） |
| TimerComponent | Component | 时间器组件（实时时钟，支持多种格式） |
| CarouselTable | Component | 轮播表格组件（基于 ECharts table 或自定义表格） |
| MaterialPanel | Component | 左侧物料面板，展示 2D 组件分类列表（M08 接入拖拽） |

**ECharts 预设主题**（5 套）：

| 主题名 | 适用场景 |
|---|---|
| default | 默认深色工业主题 |
| light | 浅色主题 |
| blue | 蓝色科技风 |
| green | 绿色环保风 |
| warm | 暖色警示风 |

### 4.4 配置变更

```yaml
# 前端无需 application.yml 配置
# ECharts 主题文件放置于 src/assets/echarts-themes/，启动时注册：
# echarts.registerTheme('default', themeJson)
```

### 4.5 依赖变更

```json
// package.json 新增/确认依赖
{
  "echarts": "5.5.x",
  "element-plus": "2.7.x",
  "pinia": "2.1.x"
}
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. 搭建画布容器 DashboardCanvas，实现 1920x1080 基准尺寸 + 2560x1440/3840x2160 缩放适配 + 网格/背景配置 + 编译验证（`npm run build`）
- [ ] 2. 定义 ComponentNode / CanvasConfig TypeScript 类型与 ComponentType 枚举 + 编译验证（`vue-tsc`）
- [ ] 3. 实现 ComponentRegistry 组件注册表，注册 12 种 2D 组件类型（含工厂函数、默认配置、属性面板 schema） + 单元测试
- [ ] 4. 实现 EChartsComponent 封装（init/setOption/resize/dispose 生命周期 + 5 套预设主题注册） + 浏览器验证（渲染柱状/折线/饼图/仪表盘/雷达/漏斗 6 种图表）
- [ ] 5. 实现 ComponentRenderer 通用渲染器，按 type 分发到具体组件 + 浏览器验证（12 种组件均可渲染）
- [ ] 6. 实现 TextComponent / ImageComponent / VideoComponent / DecorationBorder / TimerComponent / CarouselTable 基础组件 + 浏览器验证（含图片/视频加载失败占位）
- [ ] 7. 实现属性面板 PropertyPanel（基础属性：名称/可见性/锁定/X/Y/宽/高/旋转/透明度；样式属性：ECharts option 折叠分组） + 浏览器验证（属性修改实时反映到画布）
- [ ] 8. 实现 pointer-events 控制（2D 组件不遮挡 3D 交互：容器 `pointer-events: none`，组件本体 `pointer-events: auto`） + 浏览器验证
- [ ] 9. 实现 useDashboardStore Pinia store（2D 组件树、选中状态、画布配置） + 单元测试
- [ ] 10. 实现 CanvasManager 画布坐标与屏幕坐标换算 + 浏览器验证（不同分辨率下组件定位正确）
- [ ] 11. 回归验证（M01 脚手架路由/构建不破坏）
- [ ] 12. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 画布支持 1920x1080 / 2560x1440 / 3840x2160 三档分辨率，按比例缩放正确
- [ ] 12 种 2D 组件（6 图表 + 文本/图片/视频/装饰边框/时间器/轮播表格）均可正常渲染
- [ ] ECharts 6 种图表均可渲染，5 套预设主题可切换，resize 监听生效，dispose 无内存泄漏
- [ ] 属性面板基础属性（名称/可见性/锁定/X/Y/宽/高/旋转/透明度）与样式属性（ECharts option 折叠分组）配置生效
- [ ] 2D 组件不遮挡 3D 交互（pointer-events 控制正确）
- [ ] 图片/视频加载失败显示占位图，不崩溃画布
- [ ] ComponentNode 配置 JSON 结构与 Product-Spec 附录 `nodes2d[]` 元素一致
- [ ] useDashboardStore 正确管理 2D 组件树、选中状态、画布配置
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 代码符合项目规范（命名、风格、TypeScript 类型安全）
- [ ] 回归验证通过（M01 脚手架功能不破坏）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| ECharts 实例未正确 dispose 导致内存泄漏 | 高 | EChartsComponent 封装统一生命周期管理，组件 onUnmounted 钩子中调用 dispose；使用 ResizeObserver 监听尺寸变化 |
| pointer-events 控制不当导致 3D 交互被遮挡 | 高 | 画布 DOM 容器 `pointer-events: none`，仅组件本体容器 `pointer-events: auto`；测试时验证 3D 场景可旋转 |
| 高分辨率（3840x2160）下 ECharts 渲染性能下降 | 中 | 启用 ECharts `devicePixelRatio` 控制，大屏预览时按需降采样；性能不达标时限制图表数据点 ≤ 10000 |
| ECharts option 配置过于复杂，属性面板难以表单化 | 中 | 采用折叠分组 + JSON 编辑器兜底，高级 option 支持直接编辑 JSON |
| 富文本组件 contenteditable 跨浏览器一致性 | 低 | 优先使用 Element Plus 富文本封装，限制格式范围 |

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

- 2026-xx-xx 开工。执行顺序：清单 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12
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
