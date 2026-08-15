# M05 · 3D 场景导出与模型库

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 2 3D 编辑器 |
| 预估人天 | 5 |
| 前置依赖 | M04（3D 材质/灯光/相机书签） |
| 状态 | ⬜ 未开始 |

## 1. 目标

实现 3D 场景编辑器的场景导出（SceneSerializer 序列化为 .babylon 上传 MinIO）、3D 模型库（内置工业设备 glTF 模型，分类管理与拖拽添加）、模型导入到画布（射线检测落点 Y=0）能力，打通 3D 编辑器「搭建 → 导出」闭环，为 M07 大屏导入与 M09 联动提供场景文件与节点标识基础。

## 2. 前置依赖

- **模块依赖**：依赖 M04（3D 材质/灯光/相机书签）已完成，模型加载、材质配置、相机书签、动画路径已就绪
- **基础设施依赖**：
  - 数据库就绪：MySQL 8.0+（ray_scene_file 表 M01 已建，本卡新建 ray_model_library 表）
  - 文件存储就绪：MinIO（存储 .babylon 场景文件、模型库 glTF/GLB 文件、缩略图）
  - 后端脚手架就绪：若依 RuoYi-Vue-Plus 5.x + MyBatis-Plus 3.5.x
- **技术基线依赖**：见总纲第 2 节（Vue 3.4.x / Babylon.js 7.x / Spring Boot 2.7.x / MyBatis-Plus 3.5.x / MinIO）
- **全局规范依赖**：见总纲第 4 节（API 规范 /api/v1/ 前缀 + Bearer Token + 响应格式、数据库规范命名/审计字段/软删除、错误码体系-场景文件 30000 段、安全规范-文件上传白名单含 .babylon/.gltf/.glb、日志规范）

## 3. 现状

### 3.1 现有代码摸底

本卡为新建项目，M04 已就绪，提供以下可复用基础：

- 文件路径：`src/renderer/services/ModelLoader.ts`（M03 产出）、`src/renderer/services/BookmarkManager.ts`、`src/renderer/services/AnimationPathEditor.ts`（M04 产出，实际路径待 M04 落地后确认）
- 关键能力：模型加载（SceneLoader.ImportMesh）、PBRMaterial 配置、相机书签、动画路径、节点 metadata.id 体系
- 当前行为：场景在内存中可完整编辑，但无法持久化导出为 .babylon 文件，无内置模型库可拖拽添加
- 存在问题：无场景导出能力、无模型库、3D 编辑器「搭建 → 导出」闭环未打通

### 3.2 参考实现与约束

- 参考方案：Babylon.js 官方 SceneSerializer.Serialize() 文档、SceneLoader.ImportMesh 拖拽添加示例、MinIO Spring SDK 文件上传
- 约束条件：
  - 导出前校验 mesh.metadata 必须为 plain object 且含 id（见总纲第 8 节 Spike 风险 1 结论）
  - 导出时 glTF/GLB 文件路径转相对路径，便于迁移（见 Product-Spec 功能 1 场景导出）
  - 模型库单模型 ≤ 50000 三角面，贴图 ≤ 4K，支持 JPEG/WebP，glTF 内置动画导入后转 AnimationGroup（见 Product-Spec 功能 11）
  - 导出性能：SceneSerializer 序列化 + 上传 ≤ 2 秒反馈（见 Product-Spec 非功能性需求）

## 4. 改造点

### 4.1 数据模型变更

**已有表**（M01 已建，本卡不重复建）：

| 表名 | 说明 |
|---|---|
| ray_scene_file | 3D 场景文件元数据表（M01 已建），本卡通过 API 读写 |

**新建表**：

| 表名 | 说明 |
|---|---|
| ray_model_library | 3D 模型库元数据表，存储内置工业设备 glTF 模型信息 |

**ray_model_library 表结构详细设计**：

```sql
CREATE TABLE ray_model_library (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键ID',
  name          VARCHAR(100) NOT NULL COMMENT '模型名称',
  category      VARCHAR(50)  NOT NULL COMMENT '分类（equipment/structure/environment/annotation）',
  file_url      VARCHAR(500) NOT NULL COMMENT 'glTF/GLB 文件 MinIO URL',
  thumbnail_url VARCHAR(500)          COMMENT '缩略图 URL',
  face_count    INT          NOT NULL DEFAULT 0 COMMENT '三角面数',
  description   VARCHAR(500)          COMMENT '模型描述',
  sort_order    INT          NOT NULL DEFAULT 0 COMMENT '排序序号',
  -- 审计字段（遵循总纲 4.2 数据库规范）
  created_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  created_by    VARCHAR(64)           COMMENT '创建人',
  updated_by    VARCHAR(64)           COMMENT '更新人',
  deleted       TINYINT      NOT NULL DEFAULT 0 COMMENT '软删除（0=未删除，1=已删除）'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='3D 模型库元数据表';

CREATE INDEX idx_model_library_category ON ray_model_library(category);
CREATE INDEX idx_model_library_name ON ray_model_library(name);
```

**初始化数据**（内置工业设备模型，分类与数量见 Product-Spec 功能 11）：

```sql
-- 分类：equipment（工业设备）/ structure（厂房结构）/ environment（环境元素）/ annotation（标注元素）
INSERT INTO ray_model_library (name, category, file_url, thumbnail_url, face_count, description, sort_order) VALUES
('水泵',     'equipment',   '/models/equipment/pump.glb',     '/models/equipment/pump.png',     3200, '工业水泵', 1),
('阀门',     'equipment',   '/models/equipment/valve.glb',    '/models/equipment/valve.png',    1800, '工业阀门', 2),
('电机',     'equipment',   '/models/equipment/motor.glb',    '/models/equipment/motor.png',    4500, '工业电机', 3),
('储罐',     'equipment',   '/models/equipment/tank.glb',     '/models/equipment/tank.png',     8200, '立式储罐', 4),
('管道',     'equipment',   '/models/equipment/pipe.glb',    '/models/equipment/pipe.png',     1200, '工业管道', 5),
('换热器',   'equipment',   '/models/equipment/exchanger.glb','/models/equipment/exchanger.png',6800,'换热器',   6),
('风机',     'equipment',   '/models/equipment/fan.glb',      '/models/equipment/fan.png',      3900, '工业风机', 7);
-- 厂房结构/环境元素/标注元素模型由模型资产团队补充，本卡提供建表与初始化框架
```

> 模型 glTF/GLB 文件与缩略图需在 M01 MinIO 初始化时上传至 `/models/` 路径，本卡初始化 SQL 引用相对路径，运行时由后端拼接 MinIO 域名。

### 4.2 API 设计

**新增接口**：

#### POST /api/v1/scenes/upload

**描述**：上传 .babylon 场景文件到 MinIO，返回 fileUrl

**认证**：Bearer Token（JWT）

**请求头**：
- Authorization: Bearer `<token>`
- Content-Type: multipart/form-data

**请求体**（multipart/form-data）：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| file | File | 是 | 扩展名 .babylon，≤100MB | .babylon 场景文件 |
| name | string | 是 | 1-100 字符 | 场景名称 |
| projectId | number | 否 | 正整数 | 关联项目 ID（可选） |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 1001,
    "fileUrl": "https://minio.xxx.com/scenes/scene-20260815-xxx.babylon",
    "name": "车间3D场景"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 文件格式不支持（仅允许 .babylon） |
| 400 | 30002 | 文件超限（>100MB） |
| 401 | 10001 | 未认证或 token 失效 |
| 403 | 10002 | 权限不足 |
| 500 | 90002 | 文件 IO 异常（MinIO 上传失败） |

#### GET /api/v1/scenes/{id}

**描述**：获取场景文件 URL（下载/引用）

**认证**：Bearer Token（JWT）

**路径参数**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| id | number | 是 | 正整数 | 场景文件 ID |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 1001,
    "fileUrl": "https://minio.xxx.com/scenes/scene-20260815-xxx.babylon",
    "name": "车间3D场景",
    "createdAt": "2026-08-15T10:00:00Z"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证或 token 失效 |
| 403 | 10002 | 权限不足 |
| 404 | 30001 | 场景文件不存在 |

#### DELETE /api/v1/scenes/{id}

**描述**：删除场景文件（MinIO 文件 + 元数据软删除）

**认证**：Bearer Token（JWT）

**路径参数**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| id | number | 是 | 正整数 | 场景文件 ID |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": null
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证或 token 失效 |
| 403 | 10002 | 权限不足 |
| 404 | 30001 | 场景文件不存在 |
| 422 | 30003 | 场景被项目引用，无法删除 |

#### GET /api/v1/models

**描述**：获取内置 3D 模型库列表（按分类返回）

**认证**：Bearer Token（JWT）

**查询参数**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| category | string | 否 | equipment/structure/environment/annotation | 分类过滤 |
| keyword | string | 否 | 1-50 字符 | 名称模糊匹配 |

**成功响应**（200 OK）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "records": [
      {
        "id": 1,
        "name": "水泵",
        "category": "equipment",
        "fileUrl": "https://minio.xxx.com/models/equipment/pump.glb",
        "thumbnailUrl": "https://minio.xxx.com/models/equipment/pump.png",
        "faceCount": 3200,
        "description": "工业水泵",
        "sortOrder": 1
      }
    ],
    "total": 30
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证或 token 失效 |
| 500 | 90001 | 数据库异常 |

### 4.3 核心类/组件设计

**前端核心类**：

| 类名 | 类型 | 职责 | 关键方法 |
|---|---|---|---|
| SceneExporter | Service | 导出前校验、SceneSerializer 序列化、模型文件路径转相对路径、上传 MinIO | `validateBeforeExport(): ValidationResult`、`serialize(): string`、`convertToRelativePath(scene)`、`export(name): Promise<{fileUrl}>` |
| ModelLibrary | Service | 模型库列表加载、分类筛选、搜索、收藏（本地存储） | `loadModelList(category?, keyword?): Promise<Model[]>`、`toggleFavorite(id)` |
| ModelImporter | Service | 模型导入到画布、SceneLoader.ImportMesh 加载、射线检测落点 Y=0、metadata 挂载 | `importToCanvas(model, dropPoint?): Promise<Mesh>`、`pickGround(scene, x, y): Vector3` |

**前端组件**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| ExportPanel | Component | 导出按钮、导出校验反馈、导出进度、fileUrl 展示 |
| ModelLibraryPanel | Component | 模型库分类 Tab、搜索框、模型卡片列表（缩略图+名称+面数）、收藏标记 |
| ModelCard | Component | 单模型卡片，支持拖拽到画布 |

**后端核心类**：

| 类名 | 类型 | 职责 |
|---|---|---|
| SceneFileController | Controller | 处理场景文件上传/获取/删除 HTTP 请求 |
| SceneFileService | Service | 场景文件业务逻辑（MinIO 上传/查询/删除 + 元数据管理） |
| SceneFileServiceImpl | Service Impl | 场景文件业务逻辑实现 |
| SceneFileMapper | Mapper | ray_scene_file 数据访问（MyBatis-Plus） |
| RaySceneFile | Entity | ray_scene_file 数据库实体 |
| SceneFileDto | DTO | 场景文件数据传输对象 |
| ModelLibraryController | Controller | 处理模型库列表查询 HTTP 请求 |
| ModelLibraryService | Service | 模型库业务逻辑（分类查询/搜索） |
| ModelLibraryServiceImpl | Service Impl | 模型库业务逻辑实现 |
| ModelLibraryMapper | Mapper | ray_model_library 数据访问（MyBatis-Plus） |
| RayModelLibrary | Entity | ray_model_library 数据库实体 |
| ModelLibraryDto | DTO | 模型库数据传输对象 |
| MinioService | Service | MinIO 文件上传/下载/删除封装（M01 已建，本卡复用） |

### 4.4 配置变更

```yaml
# application.yml 新增配置（在 M01 基础上追加）
ray:
  scene:
    maxFileSize: 104857600  # .babylon 文件最大 100MB
    uploadPath: /scenes
  model:
    library:
      basePath: /models    # 模型库 MinIO 基础路径
      maxFaceCount: 50000  # 单模型最大三角面
```

### 4.5 依赖变更

```xml
<!-- pom.xml 新增依赖（如 M01 未引入 MinIO SDK） -->
<dependency>
  <groupId>io.minio</groupId>
  <artifactId>minio</artifactId>
  <version>8.5.x</version>
</dependency>
```

> 若 M01 已引入 MinIO SDK，本卡无需新增后端依赖。前端无新增依赖（Babylon.js 核心包由 M02 已引入）。

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。
> 验证方式与结果写入第 8 节执行日志。

- [ ] 1. ray_model_library 表迁移脚本编写 + 执行验证（MySQL 建表 + 索引 + 初始化数据）
- [ ] 2. RayModelLibrary 实体类 + ModelLibraryDto 编写 + 编译验证（`mvn compile`）
- [ ] 3. ModelLibraryMapper + ModelLibraryService + ModelLibraryServiceImpl 实现 + GET /api/v1/models 接口 + 接口测试（curl 返回分类列表）
- [ ] 4. SceneFile 相关后端类（RaySceneFile 复用 M01 已建表 / SceneFileDto / SceneFileMapper / SceneFileService）实现 + POST /api/v1/scenes/upload 接口 + 接口测试（curl 上传 .babylon 返回 fileUrl）
- [ ] 5. GET /api/v1/scenes/{id} + DELETE /api/v1/scenes/{id} 接口实现 + 接口测试（curl 获取/删除场景文件）
- [ ] 6. SceneExporter 前端类实现：导出前校验（metadata 为 plain object + mesh.metadata.id 存在性检查）+ 失败列表反馈 + 编译验证（`pnpm build`）
- [ ] 7. SceneSerializer.Serialize() 序列化 + JSON.stringify + Blob 生成 + 模型文件路径转相对路径 + 运行验证（导出后 JSON 含 metadata.id）
- [ ] 8. 上传 MinIO 集成：调用 POST /api/v1/scenes/upload + 导出进度反馈 + 性能验证（序列化 + 上传 ≤ 2 秒）
- [ ] 9. 导出失败异常处理：模型引用路径错误提示"场景导出失败，请检查模型引用路径" + 保留内存中场景状态 + 运行验证
- [ ] 10. ModelLibrary 前端类实现：调用 GET /api/v1/models 加载列表 + 分类筛选 + 搜索 + 收藏（IndexedDB 本地存储）+ 运行验证
- [ ] 11. ModelLibraryPanel + ModelCard 组件实现：分类 Tab + 搜索框 + 缩略图卡片 + 收藏标记 + 运行验证
- [ ] 12. ModelImporter 前端类实现：拖拽添加到画布（鼠标射线检测落点 Y=0）+ 点击添加到中心 + SceneLoader.ImportMesh 加载 + metadata.id 挂载 + 运行验证
- [ ] 13. glTF 内置动画转 AnimationGroup 验证：导入带动画的模型后检查 AnimationGroup 生成 + 运行验证
- [ ] 14. 导出内容完整性验证：模型节点树（含 metadata.id）+ 变换矩阵 + PBRMaterial + 灯光 + 相机 + 视角书签 + 动画路径均导出 + 运行验证
- [ ] 15. 回归验证：M02 引擎基座 + M03 模型加载变换 + M04 材质书签功能不破坏
- [ ] 16. 在第 8 节执行日志记录实测结论

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] ray_model_library 表已建，含分类索引、名称索引、初始化数据
- [ ] GET /api/v1/models 返回模型库列表（按分类，含 fileUrl/thumbnailUrl/faceCount）
- [ ] POST /api/v1/scenes/upload 上传 .babylon 到 MinIO 返回 fileUrl，文件格式/大小校验
- [ ] GET /api/v1/scenes/{id} 返回场景文件 URL
- [ ] DELETE /api/v1/scenes/{id} 删除 MinIO 文件 + 元数据软删除，被引用时拒绝删除
- [ ] 导出前校验 mesh.metadata 为 plain object 且含 id，校验失败列表反馈
- [ ] SceneSerializer.Serialize() 导出内容完整（模型节点树 + 变换矩阵 + PBRMaterial + 灯光 + 相机 + 书签 + 动画路径）
- [ ] 导出时 glTF/GLB 文件路径转相对路径
- [ ] 导出 + 上传 ≤ 2 秒反馈
- [ ] 导出失败有中文 Toast 提示且保留内存场景状态
- [ ] 模型库可拖拽添加到画布（射线检测落点 Y=0）、点击添加到中心
- [ ] glTF 内置动画导入后转 Babylon.js AnimationGroup
- [ ] 模型库支持搜索（名称模糊匹配）、收藏（本地存储）
- [ ] 单元测试覆盖率后端 ≥ 80%（Service 层）
- [ ] 接口符合总纲第 4.1 节 API 规范（路径前缀 /api/v1/、Bearer Token、响应格式）
- [ ] 数据库表符合总纲第 4.2 节规范（命名/审计字段/软删除/字符集 utf8mb4）
- [ ] 代码符合项目规范（命名、风格、注释）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| mesh.metadata 非 plain object 导致 SceneSerializer 序列化丢失（见总纲风险 1） | 高 | M03 挂载 metadata 时已用 plain object；M05 导出前再次校验，失败则提示用户修复后导出；备选方案：若 metadata 丢失，将 nodeId 存储到 mesh.name（格式 `nodeId:xxx`），见总纲第 8 节 |
| 导出 .babylon 文件过大（200 模型场景）导致上传超时 | 中 | 分片上传 MinIO；序列化时压缩纹理；监控文件大小 >50MB 时提示用户精简场景 |
| 模型库 glTF/GLB 文件未预置到 MinIO 导致加载失败 | 中 | M01 初始化脚本预置模型文件至 /models/ 路径；本卡 ModelLibrary 加载失败时显示"模型库加载失败，请检查网络"并提供重试按钮 |
| 拖拽添加时射线检测未命中地面导致模型位置异常 | 中 | 未命中时回退到画布中心 Y=0；提供事后通过属性面板调整位置 |
| 导出时模型文件路径转相对路径逻辑错误导致迁移后无法加载 | 中 | 仅转换 MinIO 基础路径部分，保留文件名；导出后预加载验证相对路径可解析 |
| 删除被项目引用的场景文件导致大屏 3D 场景丢失 | 高 | DELETE 接口查询 ray_scene_file 是否被项目引用，被引用时返回 422 拒绝删除并提示用户先解除引用 |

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

- 2026-xx-xx 开工。执行顺序：ray_model_library 建表 → 后端实体/DTO → ModelLibrary 接口 → SceneFile 接口 → SceneExporter 校验 → 序列化+路径转换 → MinIO 上传 → 导出异常处理 → ModelLibrary 前端 → 模型库面板 → ModelImporter 拖拽 → 动画转 AnimationGroup → 导出完整性验证 → 回归验证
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
