# M09 · 2D/3D 融合交互

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 4 融合持久化 |
| 预估人天 | 7 |
| 前置依赖 | M07, M08 |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现大屏编辑器中 3D 模型与 2D 组件的双向联动事件系统：基于全局 EventBus 支持触发器（3D 模型单击/双击/悬停、2D 组件点击/值变化、数据阈值）→ 动作（3D 材质覆盖/动画播放/显隐/视角书签切换/漫游路径、2D 数据更新/显隐/样式切换/详情面板、通用超链接）的配置化联动，支持一对多广播、参数传递、事件链深度限制（5 层）防死循环。本模块是 RayData 区别于"2D 大屏 + 3D 摆设"拼凑方案的核心差异化能力，对应 PRD 功能 4。

## 2. 前置依赖

- **模块依赖**：
  - M07（3D 场景导入与只读展示）已完成：提供 3D 节点树访问、`mesh.metadata.id` 锚点、`MaterialOverrideManager` 材质覆盖层管理器
  - M08（拖拽布局与图层树）已完成：提供 2D 组件实例列表、组件选中机制、图层树
- **基础设施依赖**：无后端依赖（纯前端模块）
- **技术基线依赖**（见总纲第 2 节）：
  - Babylon.js 7.x（`scene.onPointerObservable` / `scene.pick` / `AnimationGroup` / `mesh.setEnabled`）
  - Pinia 2.1.x、Element Plus 2.7.x、Vue 3.4.x、TypeScript 5.x
- **全局规范依赖**：见总纲第 4 节（错误码体系、日志规范、安全规范）
- **关联总纲风险**：风险 1（`mesh.metadata.id` 序列化保留，M07 已验证）、风险 2（材质覆盖层 clone 方案，M07 已落地 `MaterialOverrideManager`）

## 3. 现状

### 3.1 现有代码摸底（依赖模块已实现）

- **3D 节点访问**（M07）：
  - 文件路径：`src/renderer/scene/runtime/SceneRuntime.ts`
  - 类名：`SceneRuntime`
  - 关键方法：`getNodeByMetadataId(nodeId: string) → TransformNode | null`、`getMeshList() → AbstractMesh[]`
  - 当前行为：3D 场景只读加载后提供节点查询，节点 `metadata.id` 作为唯一标识
  - 可复用：是

- **材质覆盖层管理**（M07）：
  - 文件路径：`src/renderer/scene/runtime/MaterialOverrideManager.ts`
  - 类名：`MaterialOverrideManager`
  - 关键方法：`applyOverride(nodeId, { albedoColor?, alpha?, emissiveColor?, emissiveIntensity? }) → void`、`clearOverride(nodeId) → void`、`getOverride(nodeId) → OverrideConfig | null`
  - 当前行为：clone 原始 PBRMaterial 生成覆盖层，运行时修改覆盖层不破坏原始材质
  - 可复用：是（M09 的 `MaterialOverrideExecutor` 直接调用）

- **2D 组件管理**（M08）：
  - 文件路径：`src/renderer/dashboard/store/useDashboardStore.ts`
  - 类名：`useDashboardStore`（Pinia store）
  - 关键方法：`getNodeById(id) → Node2D | null`、`updateNodeStyle(id, style) → void`、`updateNodeData(id, data) → void`、`setNodeVisible(id, visible) → void`
  - 当前行为：管理 nodes2d 列表，提供组件属性更新
  - 可复用：是

### 3.2 参考实现（新建部分）

- **EventBus 模式**：参考 mitt 等发布订阅库，但本模块自研以支持事件链深度控制、参数传递、唯一 ID 管理
- **Babylon.js 指针事件**：`scene.onPointerObservable.add((info) => {}, PointerEventTypes.POINTERTAP | POINTERMOVE | POINTERDOUBLETAP)`
- **视角书签动画过渡**：`Babylon.js Animation` 对 `camera.alpha/beta/radius/target` 创建关键帧动画

## 4. 改造点

### 4.1 数据模型变更

无数据库变更（纯前端模块）。事件配置运行时存于 `useEventStore`，持久化时序列化到大屏项目 JSON 的 `eventBus` 数组（由 M10 负责落库）。

**事件配置运行时数据结构**：

```typescript
// 单个联动关系配置
interface EventBinding {
  id: string;                    // 唯一 ID（uuid v4）
  name: string;                  // 联动名称（用户可读）
  enabled: boolean;              // 启用状态
  trigger: TriggerConfig;        // 触发器
  action: ActionConfig;          // 动作
  params: EventParam[];          // 参数传递配置
  status: 'normal' | 'targetLost' | 'nodeLost';  // 运行时状态标记
}

interface TriggerConfig {
  type: '3d-model' | '2d-component' | 'data-threshold';
  // 3d-model: { nodeId, eventType: 'click'|'doubleClick'|'hover' }
  // 2d-component: { componentId, eventType: 'click'|'valueChange' }
  // data-threshold: { dataSourceId, field, operator: '>'|'<'|'>='|'<='|'==', threshold }
  payload: Record<string, any>;
}

interface ActionConfig {
  type: '3d-materialOverride' | '3d-playAnimation' | '3d-toggleVisible' | '3d-switchBookmark' | '3d-playRoamPath'
      | '2d-updateData' | '2d-toggleVisible' | '2d-switchStyle' | '2d-showDetailPanel'
      | 'common-openLink';
  // 3d-materialOverride: { nodeId, override: { albedoColor?, alpha?, emissiveColor?, emissiveIntensity? } }
  // 3d-playAnimation: { nodeId, animationName, loop: boolean }
  // 3d-toggleVisible: { nodeId }
  // 3d-switchBookmark: { bookmarkId, transitionDuration: 1000 }
  // 3d-playRoamPath: { pathId, mode: 'loop'|'once'|'pingPong' }
  // 2d-updateData: { componentId, data: any }
  // 2d-toggleVisible: { componentId }
  // 2d-switchStyle: { componentId, styleKey, styleValue }
  // 2d-showDetailPanel: { componentId, panelConfig }
  // common-openLink: { url, target: '_blank'|'_self' }
  payload: Record<string, any>;
}

interface EventParam {
  source: string;     // 触发组件属性路径，如 'metadata.id'、'value'、'data[0].温度'
  target: string;     // 目标动作参数路径，如 'override.emissiveColor'、'data.deviceId'
}
```

### 4.2 API 设计

无（纯前端模块，无后端接口变更）。

### 4.3 核心类/组件设计

**前端**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| `EventBus` | Service | 全局事件总线，一对多广播，事件链深度控制 | `emit(eventType, payload, depth) → void`、`on(eventType, handler) → string`、`off(handlerId) → void`、`getChainDepth() → number` |
| `TriggerManager` | Service | 触发器管理，监听 3D/2D/数据源事件并转换为 EventBus 事件 | `registerTrigger(config) → void`、`unregisterTrigger(id) → void`、`bindScene(scene) → void`、`bindComponent(component) → void` |
| `ActionExecutor` | Service | 动作执行器框架，按动作类型分发到具体执行器，捕获异常 | `execute(actionConfig, params) → void`、`registerExecutor(actionType, executor) → void` |
| `MaterialOverrideExecutor` | Executor | 3D 材质覆盖执行器，调用 M07 `MaterialOverrideManager` | `execute(payload, params) → void` |
| `AnimationExecutor` | Executor | 3D 动画执行器（播放 AnimationGroup、漫游路径） | `execute(payload, params) → void` |
| `VisibilityExecutor` | Executor | 3D 显隐执行器（`mesh.setEnabled`） | `execute(payload, params) → void` |
| `BookmarkExecutor` | Executor | 3D 视角书签切换执行器（动画过渡） | `execute(payload, params) → void` |
| `ChartUpdateExecutor` | Executor | 2D 图表数据更新执行器（调用 `useDashboardStore.updateNodeData`） | `execute(payload, params) → void` |
| `ComponentStyleExecutor` | Executor | 2D 组件显隐/样式切换执行器 | `execute(payload, params) → void` |
| `DetailPanelExecutor` | Executor | 2D 详情面板弹出执行器 | `execute(payload, params) → void` |
| `OpenLinkExecutor` | Executor | 通用超链接打开执行器 | `execute(payload, params) → void` |
| `useEventStore` | Pinia Store | 事件配置列表、启用状态管理 | `bindings: Ref<EventBinding[]>`、`addBinding()/updateBinding()/removeBinding()/toggleBinding(id)` |
| `EventConfigPanel` | Component | 属性面板「事件」标签页，触发器+动作+参数表单 | 配置型组件 |
| `EventListPanel` | Component | 事件列表管理（查看/编辑/删除/禁用，状态标记） | 配置型组件 |

**执行器注册表模式**：`ActionExecutor` 维护 `Map<ActionType, Executor>`，新增动作类型只需注册新执行器，符合开闭原则。JS 脚本动作后置 V2.0，预留 `common-runScript` 类型。

### 4.4 配置变更

无。

### 4.5 依赖变更

无（使用现有 Babylon.js / Pinia / Element Plus，无新增依赖）。

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. `EventBus` 核心实现 + 单元测试：发布订阅、唯一 handler ID、禁用过滤、参数透传、事件链深度 ≥5 中断并告警
- [ ] 2. `useEventStore` Pinia store 实现 + 单元测试：bindings 列表 CRUD、enabled 切换、status 标记（normal/targetLost/nodeLost）
- [ ] 3. `TriggerManager` 实现 + 单元测试：
  - 3D 模型触发器：`scene.onPointerObservable` 监听 POINTERTAP（单击）/POINTERDOUBLETAP（双击）/POINTERMOVE（悬停，节流 100ms）+ `scene.pick` 命中检测 + `metadata.id` 提取
  - 2D 组件触发器：绑定组件 click/valueChange 事件
  - 数据触发器：订阅数据源值变化，阈值判断（M11 数据源未就绪时 mock）
- [ ] 4. `ActionExecutor` 框架实现 + 单元测试：执行器注册表、按类型分发、try/catch 异常捕获不阻断、事件链深度+1 传递
- [ ] 5. `MaterialOverrideExecutor` 实现 + 单元测试：调用 M07 `MaterialOverrideManager.applyOverride`，支持 albedoColor/alpha/emissiveColor/emissiveIntensity，验证不破坏原始 PBRMaterial
- [ ] 6. `AnimationExecutor` 实现 + 单元测试：按 nodeId + animationName 查找 AnimationGroup 并 play，支持 loop 参数；漫游路径按 mode（loop/once/pingPong）播放
- [ ] 7. `VisibilityExecutor` 实现 + 单元测试：按 nodeId 查找 mesh，`mesh.setEnabled(!current)` 切换显隐
- [ ] 8. `BookmarkExecutor` 实现 + 单元测试：读取书签 camera 参数，创建 Babylon.js Animation 关键帧过渡（默认 1000ms），过渡期间禁用用户相机输入
- [ ] 9. `ChartUpdateExecutor` / `ComponentStyleExecutor` / `DetailPanelExecutor` 实现 + 单元测试：调用 `useDashboardStore` 更新图表数据、切换显隐/样式、弹出详情面板
- [ ] 10. `OpenLinkExecutor` 实现 + 单元测试：`window.open(url, target)`，校验 url 协议白名单（http/https，禁 javascript:）
- [ ] 11. 事件配置 UI（`EventConfigPanel`）：属性面板「事件」标签页，触发器类型选择 + 动作类型选择 + 参数表单（动态渲染）+ 参数传递配置
- [ ] 12. 事件列表 UI（`EventListPanel`）：查看/编辑/删除/禁用联动关系，目标组件删除标记"目标丢失"、3D 节点丢失标记"3D 节点丢失"（监听 M07 场景更新和 M08 组件删除事件）
- [ ] 13. 参数传递引擎实现 + 单元测试：触发组件按 `params.source` 路径取值（支持 `metadata.id`、`value`、`data[0].field`），按 `params.target` 路径写入动作 payload
- [ ] 14. 集成测试 + 端到端验证：
  - 点击 3D 设备 → 2D 图表更新数据 + 弹详情面板
  - 2D 开关切换 → 3D 模型材质覆盖层变色 + 启动旋转动画
  - 数据阈值超限（mock）→ 3D 模型 emissiveColor 变红 + 2D 报警列表更新
  - 事件链深度 6 层 → 第 6 层中断并控制台告警
  - 目标组件删除 → 标记"目标丢失"，Toast 提示
- [ ] 15. 回归验证：M07 只读展示正常、M08 拖拽布局/图层树正常、无事件配置时画布性能无回退
- [ ] 16. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 触发器 3 类全部可用：3D 模型（单击/双击/悬停）、2D 组件（点击/值变化）、数据阈值（大于/小于/等于等）
- [ ] 动作 3 类全部可用：
  - 3D 目标动作：材质覆盖（颜色/透明度/emissiveColor/emissiveIntensity，不破坏原始 PBRMaterial）、AnimationGroup 播放、显隐切换、视角书签动画过渡、漫游路径播放
  - 2D 目标动作：图表数据更新、组件显隐、样式切换、详情面板弹出
  - 通用动作：打开超链接
- [ ] EventBus 支持一对多广播，每个联动关系唯一 ID
- [ ] 事件配置支持查看/编辑/删除/禁用
- [ ] 事件参数传递正确（触发组件属性值 → 目标动作参数）
- [ ] 事件链深度超过 5 层自动中断并告警，无死循环
- [ ] 目标组件删除标记"目标丢失"、3D 节点丢失标记"3D 节点丢失"，Toast 提示用户处理
- [ ] 动作执行异常被捕获，控制台输出错误，不阻断画布其他交互
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过（3 个端到端联动场景验证通过）
- [ ] 回归验证通过（M07/M08 功能不破坏）
- [ ] 代码符合项目规范（命名、风格、TypeScript 类型）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 事件链死循环（A 触发 B，B 触发 A） | 高 | EventBus 维护当前事件链深度（ThreadLocal 式栈），超过 5 层中断并控制台 WARN 告警 |
| 3D 节点丢失（场景文件更新后 metadata.id 变化） | 中 | 加载场景后校验所有事件配置的 nodeId，未匹配的标记 status='nodeLost'，Toast 提示用户重新选择目标 |
| 悬停事件性能（pointerMove 频繁触发） | 中 | 悬停触发器节流 100ms，且仅当命中节点变化时才触发（同节点悬停不重复触发） |
| 材质覆盖破坏原始 PBRMaterial | 高 | 复用 M07 `MaterialOverrideManager` 的 clone 覆盖层方案，运行时只修改覆盖层，3D 编辑器原始材质不变 |
| 目标组件被删除后事件残留 | 中 | 监听 M08 组件删除事件，自动标记 status='targetLost'，不自动删除配置（用户可手动处理） |
| 视角书签过渡与用户相机操作冲突 | 低 | 过渡动画期间 `camera.detachControl()`，结束后 `attachControl()` |
| 超链接 XSS（javascript: 协议） | 中 | `OpenLinkExecutor` 校验 url 协议白名单（仅 http/https），非法协议拒绝执行并告警 |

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

- 2026-xx-xx 开工。执行顺序：EventBus → useEventStore → TriggerManager → ActionExecutor 框架 → 各执行器 → UI → 参数传递 → 集成测试 → 回归验证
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
