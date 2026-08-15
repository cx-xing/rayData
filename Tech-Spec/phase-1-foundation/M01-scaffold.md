# M01 · 项目脚手架与基础设施

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 1 基础 |
| 预估人天 | 5 |
| 前置依赖 | 无 |
| 状态 | ⬜ 未开始 / 🟨 进行中 / 🟩 已完成 / 🟥 阻塞 / ⏸ 暂停 |

## 1. 目标

完成前后端项目脚手架与基础设施搭建：前端 Vue3 + TS + Vite 项目初始化并集成 Element Plus / Pinia / Vue Router / Dexie.js / Axios，后端 Spring Boot + 若依 RuoYi-Vue-Plus 集成并配置 MySQL / Redis / MinIO；定义路由结构、顶部导航栏、全局 axios 拦截器与错误码体系，初始化数据库表与 MinIO bucket，让后续所有模块拥有可运行的最小工程基座。

## 2. 嚴置依赖

- **模块依赖**：无（项目起点）
- **基础设施依赖**：
  - MySQL 8.0 实例就绪（建库 raydata，账号 raydata/raydata）
  - Redis 6.0 实例就绪
  - MinIO 实例就绪（控制台可访问，AccessKey/SecretKey 已签发）
  - Node.js 18 LTS+ / OpenJDK 11+ / Maven 3.6+ 已安装
  - Nginx 1.20+ 预留（部署阶段使用）
- **技术基线依赖**：见总纲第 2 节技术栈基线
- **全局规范依赖**：见总纲第 4 节（API 规范、数据库规范、错误码体系、安全规范、日志规范），本卡仅引用不重复定义

## 3. 现状

### 3.1 现有代码摸底

无存量代码。本卡为项目起点，目录为空。

### 3.2 参考实现

- 前端参考 Vue 官方 Vite 脚手架 `npm create vite@latest raydata-web -- --template vue-ts`，再按需集成 Element Plus / Pinia / Vue Router
- 后端参考若依 RuoYi-Vue-Plus 5.x 官方仓库 `https://github.com/dromara/RuoYi-Vue-Plus`，基于其 vueplus 分支裁剪为后端工程（前端 Vue 由本项目自行替换，不使用若依自带前端）
- 约束：私有化部署，所有组件部署在客户内网；前端构建产物经 Nginx 部署，后端以 jar 形式启动

## 4. 改造点

### 4.1 数据模型变更

**新建表**：

| 表名 | 说明 |
|---|---|
| ray_project | 大屏项目表，存储项目元数据与配置 JSON |
| ray_scene_file | 3D 场景文件元数据表，记录 MinIO 上的 .babylon 文件 |

若依自带表 `sys_user` / `sys_role` / `sys_menu` / `sys_user_role` / `sys_role_menu` 不在本卡定义，由若依初始化脚本提供。

**表结构详细设计**：

```sql
-- 大屏项目表
CREATE TABLE ray_project (
  id           BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
  name         VARCHAR(100) NOT NULL COMMENT '项目名称',
  description  VARCHAR(500) COMMENT '项目描述',
  scene_url    VARCHAR(500) COMMENT '关联 3D 场景文件 URL（MinIO 路径）',
  config_json  JSON COMMENT '大屏项目配置 JSON（RayData Dashboard Schema v1.1）',
  created_at   DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at   DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  created_by   BIGINT COMMENT '创建人 ID（sys_user.id）',
  updated_by   BIGINT COMMENT '更新人 ID（sys_user.id）',
  deleted      TINYINT DEFAULT 0 COMMENT '软删除：0=未删除，1=已删除'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='大屏项目表';

CREATE INDEX idx_ray_project_name ON ray_project(name);
CREATE INDEX idx_ray_project_created_by ON ray_project(created_by);

-- 3D 场景文件元数据表
CREATE TABLE ray_scene_file (
  id           BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
  name         VARCHAR(200) NOT NULL COMMENT '场景文件名称（含 .babylon 扩展）',
  file_url     VARCHAR(500) NOT NULL COMMENT 'MinIO 文件路径',
  file_size    BIGINT NOT NULL COMMENT '文件大小（字节）',
  created_at   DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at   DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  created_by   BIGINT COMMENT '上传人 ID（sys_user.id）',
  updated_by   BIGINT COMMENT '更新人 ID（sys_user.id）',
  deleted      TINYINT DEFAULT 0 COMMENT '软删除：0=未删除，1=已删除'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='3D 场景文件元数据表';

CREATE INDEX idx_ray_scene_file_name ON ray_scene_file(name);
CREATE INDEX idx_ray_scene_file_created_by ON ray_scene_file(created_by);
```

**初始化数据**：

```sql
-- 预置一个示例项目，便于联调验证
INSERT INTO ray_project (name, description, config_json, created_by, updated_by)
VALUES ('示例项目', 'M01 脚手架联调用', '{"version":"1.1","meta":{},"canvas":{"width":1920,"height":1080},"nodes2d":[],"scene3d":{},"eventBus":[]}', 1, 1);
```

### 4.2 API 设计

> 路径前缀 `/api/v1/`，认证 Bearer Token（JWT），响应格式 `{ code, msg, data }`，错误码体系见总纲 4.3。本卡仅列出本卡新增接口。

#### POST /api/v1/projects

**描述**：创建大屏项目

**认证**：Bearer Token（JWT）

**请求体**：
```json
{
  "name": "车间监控大屏",
  "description": "A 区车间数字孪生",
  "sceneUrl": "",
  "configJson": "{\"version\":\"1.1\",\"canvas\":{\"width\":1920,\"height\":1080},\"nodes2d\":[],\"scene3d\":{},\"eventBus\":[]}"
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| name | string | 是 | 1-100 字符 | 项目名称 |
| description | string | 否 | ≤500 字符 | 项目描述 |
| sceneUrl | string | 否 | ≤500 字符，URL 格式 | 关联 3D 场景文件 URL |
| configJson | string | 否 | 合法 JSON 字符串 | 大屏配置 JSON |

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 1,
    "name": "车间监控大屏",
    "description": "A 区车间数字孪生",
    "sceneUrl": "",
    "configJson": "{\"version\":\"1.1\",...}",
    "createdAt": "2026-08-15T10:00:00",
    "createdBy": 1
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数缺失或格式错误 |
| 401 | 10001 | 未认证或 token 失效 |
| 422 | 20002 | 项目名重复 |

#### GET /api/v1/projects

**描述**：分页查询当前用户的大屏项目列表

**认证**：Bearer Token（JWT）

**查询参数**：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| page | int | 否 | 默认 1 |
| size | int | 否 | 默认 20 |
| name | string | 否 | 名称模糊匹配 |
| sort | string | 否 | 默认 `createdAt,desc` |

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "records": [
      { "id": 1, "name": "车间监控大屏", "description": "...", "sceneUrl": "", "createdAt": "2026-08-15T10:00:00" }
    ],
    "total": 1,
    "page": 1,
    "size": 20
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证 |
| 400 | 40001 | 参数格式错误 |

#### GET /api/v1/projects/{id}

**描述**：获取项目详情（含完整 configJson）

**认证**：Bearer Token（JWT）

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 1,
    "name": "车间监控大屏",
    "description": "...",
    "sceneUrl": "...",
    "configJson": "{...}",
    "createdAt": "2026-08-15T10:00:00",
    "updatedAt": "2026-08-15T10:00:00"
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 404 | 20001 | 项目不存在 |
| 403 | 10002 | 无权访问该项目 |
| 401 | 10001 | 未认证 |

#### PUT /api/v1/projects/{id}

**描述**：更新项目（名称、描述、sceneUrl、configJson）

**认证**：Bearer Token（JWT）

**请求体**：同 POST，所有字段均可选

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 404 | 20001 | 项目不存在 |
| 422 | 20002 | 项目名重复 |

#### DELETE /api/v1/projects/{id}

**描述**：软删除项目

**认证**：Bearer Token（JWT）

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 404 | 20001 | 项目不存在 |
| 403 | 10002 | 无权删除 |

#### POST /api/v1/scenes/upload

**描述**：上传 .babylon 场景文件到 MinIO 并写入元数据

**认证**：Bearer Token（JWT）

**请求体**：`multipart/form-data`

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| file | file | 是 | 后缀 `.babylon`，大小 ≤ 50MB | 场景文件 |

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "id": 10,
    "name": "车间场景.babylon",
    "fileUrl": "scenes/2026/08/车间场景_xxxx.babylon",
    "fileSize": 1048576
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40002 | 文件格式不支持或大小超限 |
| 401 | 10001 | 未认证 |
| 500 | 90002 | MinIO 上传异常 |

#### GET /api/v1/scenes/{id}

**描述**：下载场景文件（流式返回二进制）

**认证**：Bearer Token（JWT）

**成功响应**（200）：`application/octet-stream`，Header `Content-Disposition: attachment; filename="xxx.babylon"`

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 404 | 30001 | 文件不存在 |
| 500 | 90002 | MinIO 读取异常 |

### 4.3 核心类/组件设计

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| RayProjectController | Controller | 大屏项目 CRUD HTTP 接口 |
| RayProjectService | Service | 项目业务逻辑 |
| RayProjectServiceImpl | Service Impl | 业务实现 |
| RayProjectMapper | Mapper | MyBatis-Plus 数据访问 |
| RayProject | Entity | 数据库实体 |
| RayProjectDto | DTO | 入参/出参传输对象 |
| RaySceneFileController | Controller | 场景文件上传/下载接口 |
| RaySceneFileService | Service | 场景文件业务逻辑（含 MinIO 调用） |
| RaySceneFileServiceImpl | Service Impl | 业务实现 |
| RaySceneFileMapper | Mapper | 数据访问 |
| RaySceneFile | Entity | 数据库实体 |
| MinioService | Service | MinIO 客户端封装（上传/下载/删除） |
| GlobalExceptionHandler | Component | 统一异常处理，转换为错误码响应 |

**前端**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| App.vue | Root | 根组件 + RouterView |
| TopNav.vue | Component | 顶部导航栏，含 3D 编辑器/大屏编辑器切换 + 用户菜单 |
| HomeView.vue | Page | 首页（项目列表入口） |
| LoginView.vue | Page | 登录页（M14 完善，本卡预留路由） |
| Editor3DView.vue | Page | 3D 编辑器壳页面（M02+ 实现） |
| DashboardView.vue | Page | 大屏编辑器壳页面（M06+ 实现） |
| router/index.ts | Module | 路由表 + 路由守卫 |
| stores/user.ts | Store | 当前用户状态（token/userInfo） |
| utils/request.ts | Module | axios 实例 + 拦截器（token 注入、错误处理、401 跳转登录） |
| utils/db.ts | Module | Dexie.js 封装（草稿表结构） |

**路由结构**：

| 路径 | 组件 | 说明 |
|---|---|---|
| `/` | HomeView | 首页/项目列表 |
| `/login` | LoginView | 登录页 |
| `/3d-editor/:sceneId` | Editor3DView | 3D 场景编辑器 |
| `/dashboard/:projectId` | DashboardView | 大屏编辑器 |

### 4.4 配置变更

```yaml
# application.yml（后端）
server:
  port: 8080
  servlet:
    context-path: /

spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/raydata?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
    username: raydata
    password: raydata
  redis:
    host: localhost
    port: 6379
    database: 0
    timeout: 10s
  servlet:
    multipart:
      max-file-size: 50MB
      max-request-size: 50MB

# 若依配置
ruoyi:
  name: RayData
  version: 1.0.0
  demoEnabled: false

# JWT 配置
jwt:
  secret: raydata-jwt-secret-key-change-in-prod
  expiration: 7200        # 2 小时
  refreshExpiration: 604800 # 7 天

# MinIO 配置
minio:
  endpoint: http://localhost:9000
  accessKey: raydata
  secretKey: raydata123
  bucket: scenes   # 默认 bucket（实际由多个 bucket 共用：scenes/models/images）

# 日志
logging:
  level:
    com.raydata: DEBUG
    org.springframework: INFO
```

**前端**（`vite.config.ts`）：
```ts
export default defineConfig({
  plugins: [vue()],
  resolve: { alias: { '@': resolve(__dirname, 'src') } },
  server: {
    port: 5173,
    proxy: {
      '/api': { target: 'http://localhost:8080', changeOrigin: true }
    }
  }
});
```

**前端**（`.env.development`）：
```
VITE_API_BASE_URL=/api/v1
VITE_APP_TITLE=RayData 数字孪生大屏编辑器
```

### 4.5 依赖变更

**前端**（`package.json` 关键依赖）：
```json
{
  "dependencies": {
    "vue": "3.4.x",
    "vue-router": "4.3.x",
    "pinia": "2.1.x",
    "element-plus": "2.7.x",
    "@element-plus/icons-vue": "2.3.x",
    "axios": "1.7.x",
    "dexie": "4.x"
  },
  "devDependencies": {
    "vite": "5.x",
    "@vitejs/plugin-vue": "5.x",
    "typescript": "5.x",
    "vue-tsc": "2.x"
  }
}
```

**后端**（`pom.xml` 关键依赖，基于若依 RuoYi-Vue-Plus 5.x 裁剪）：
```xml
<!-- 若依核心 -->
<dependency>
  <groupId>com.ruoyi</groupId>
  <artifactId>ruoyi-framework</artifactId>
  <version>5.x</version>
</dependency>
<!-- MinIO -->
<dependency>
  <groupId>io.minio</groupId>
  <artifactId>minio</artifactId>
  <version>8.5.x</version>
</dependency>
<!-- MyBatis-Plus（若依自带） -->
<dependency>
  <groupId>com.baomidou</groupId>
  <artifactId>mybatis-plus-boot-starter</artifactId>
  <version>3.5.x</version>
</dependency>
```

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。验证方式与结果写入第 8 节执行日志。

- [ ] 1. 创建工程目录结构：`Tech-Spec/phase-1-foundation/` 模块卡就绪（已就绪）
- [ ] 2. 前端初始化：`npm create vite@latest raydata-web -- --template vue-ts`，验证 `npm run dev` 启动成功
- [ ] 3. 前端集成 Element Plus / Pinia / Vue Router / Axios / Dexie.js，验证 `npm run build` 通过
- [ ] 4. 前端定义路由表（`/`、`/login`、`/3d-editor/:sceneId`、`/dashboard/:projectId`）+ 占位页面，验证浏览器可访问各路由
- [ ] 5. 前端实现 TopNav.vue 顶部导航栏 + 双模块切换入口，验证点击切换路由
- [ ] 6. 前端实现 `utils/request.ts` axios 拦截器（token 注入、错误统一处理、401 跳转登录），验证无 token 访问受保护接口跳转登录
- [ ] 7. 后端基于若依 RuoYi-Vue-Plus 5.x 裁剪为 raydata-server 工程，配置 application.yml，验证 `mvn spring-boot:run` 启动成功
- [ ] 8. 数据库初始化脚本编写（含 ray_project、ray_scene_file 两张表 + 示例数据），执行验证 `mysql -u raydata -p < init.sql` 成功
- [ ] 9. 后端实现 RayProject / RaySceneFile 实体类 + Mapper + DTO，验证 `mvn compile` 通过
- [ ] 10. 后端实现 RayProjectController + Service 完整 CRUD，验证 curl 创建/查询/更新/删除接口均符合设计
- [ ] 11. 后端集成 MinIO，初始化 bucket（scenes / models / images），验证 mc ls 或代码上传一个测试文件成功
- [ ] 12. 后端实现 RaySceneFileController（upload + download），验证 curl 上传 .babylon 文件 + 下载文件成功
- [ ] 13. 后端实现 GlobalExceptionHandler 统一异常处理，验证错误响应格式 `{ code, msg, data }` 符合总纲 4.3
- [ ] 14. 集成联调：前端通过 axios 调用后端 `/api/v1/projects` 列表接口，验证浏览器渲染示例项目列表
- [ ] 15. 回归验证：现有功能不破坏（项目起点，验证脚手架可正常构建与启动）
- [ ] 16. 在第 8 节执行日志记录实测结论，将看板状态改为 🟩

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 前端 `npm run build` 通过，`npm run dev` 启动后浏览器可访问 `/`、`/login`、`/3d-editor/:sceneId`、`/dashboard/:projectId` 四条路由
- [ ] 前端 TopNav 双模块切换可正常路由
- [ ] 前端 axios 拦截器在 401 时自动跳转登录
- [ ] 后端 `mvn spring-boot:run` 启动成功，`/api/v1/projects` 系列接口符合设计（路径、方法、入参出参、错误码）
- [ ] 数据库 ray_project、ray_scene_file 表结构、字段、索引与设计一致，软删除字段存在
- [ ] MinIO bucket `scenes` / `models` / `images` 已初始化，上传/下载接口可用
- [ ] 错误响应格式统一为 `{ code, msg, data }`，错误码分类符合总纲 4.3
- [ ] 单元测试覆盖率 ≥ 80%（后端 Service 层关键方法）
- [ ] 集成测试通过（前端列表接口联调）
- [ ] 回归验证通过（现有功能不破坏）
- [ ] 代码符合项目规范（命名、风格、注释）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 若依 RuoYi-Vue-Plus 5.x 默认携带自身前端，与本项目前端冲突 | 中 | 后端裁剪为纯 API 工程，禁用若依前端模块（ruoyi-admin 内的 vue 模块移除或忽略） |
| MinIO 公网访问与私有化部署冲突 | 低 | 私有化场景 MinIO 与后端同机房，使用内网 endpoint，前端通过后端代理下载（不直连 MinIO） |
| 大文件上传（≤50MB .babylon）触发 Spring Boot multipart 限制或网关超时 | 中 | application.yml 配置 `max-file-size: 50MB`，Nginx 预留 `client_max_body_size 50m` 与 `proxy_read_timeout 300s` |
| 前端 vite proxy 在生产环境无效 | 低 | 生产环境由 Nginx 反向代理 `/api/*` → 后端，开发环境用 vite proxy 即可 |
| 数据库表名前缀 `ray_` 与若依 `sys_` 前缀并存 | 低 | 业务表统一 `ray_` 前缀，系统表保留 `sys_`，符合总纲 4.2 命名规范 |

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

- 2026-xx-xx 开工。执行顺序：清单 1→2→3→...→16，按依赖推进
- 2026-xx-xx 清单 1 完成：创建 phase-1-foundation 目录与本模块卡文件（验证：目录存在）
- 2026-xx-xx 清单 2 完成：前端 vite 脚手架初始化（验证：`npm run dev` 启动 5173 端口）
- 2026-xx-xx 清单 6 完成：axios 拦截器（验证：401 跳转登录，token 注入正常）
- 2026-xx-xx 清单 8 完成：数据库初始化脚本（验证：mysql 执行成功，两张表存在，示例数据可查）
- 2026-xx-xx 清单 10 完成：项目 CRUD 接口（验证：curl 五个接口均符合设计）
- 2026-xx-xx 清单 11 完成：MinIO bucket 初始化（验证：上传测试文件成功）
- 2026-xx-xx 清单 14 完成：前后端联调（验证：浏览器列表页渲染示例项目）
- 2026-xx-xx 发现文档与代码差异：...（已回写到第 7.2 节，并更新第 4 节/第 5 节）
- 2026-xx-xx 阻塞：...（已记录到第 7.3 节，状态转 🟥）
- 2026-xx-xx 阻塞解除：...（状态恢复 🟨）
- 2026-xx-xx 模块卡验收：...（验收标准 X/X 通过，回归验证通过，看板转 🟩）
