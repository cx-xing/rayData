# M14 · 认证授权与项目管理

| 属性 | 值 |
|---|---|
| 优先级 / 里程碑 | P0 / Phase 1 基础 |
| 预估人天 | 5 |
| 前置依赖 | M01 |
| 状态 | ⬜ 未开始 / 🟨 进行中 / 🟩 已完成 / 🟥 阻塞 / ⏸ 暂停 |

## 1. 目标

基于若依 RuoYi-Vue-Plus 的 RBAC 权限体系（用户/角色/菜单三级），集成并定制认证授权能力：实现登录（用户名+密码 → JWT token + refreshToken）、登出、刷新 token、获取当前用户信息四类接口；前端实现登录页、路由守卫（token + 权限校验）、token 管理（localStorage + axios 拦截器）；并在 M01 已定义的项目 CRUD 接口上实现业务逻辑与权限校验（用户仅能访问授权项目），可选新增 `project_member` 关联表实现项目共享。

## 2. 前置依赖

- **模块依赖**：M01（项目脚手架与基础设施）已完成 —— 需要 ray_project 表、ray_scene_file 表、若依 sys_user/sys_role/sys_menu 表、axios 拦截器骨架、路由结构、登录页占位
- **基础设施依赖**：
  - MySQL 8.0 实例就绪（raydata 库 + 若依系统表已初始化）
  - Redis 6.0 实例就绪（用于 token 缓存、限流）
  - 若依 RuoYi-Vue-Plus 5.x 后端集成就绪（M01 完成）
- **技术基线依赖**：见总纲第 2 节，Spring Boot 2.7.x / JWT / BCrypt / 若依框架
- **全局规范依赖**：见总纲第 4 节（API 规范、数据库规范、错误码体系、安全规范、日志规范），本卡仅引用不重复定义

## 3. 现状

### 3.1 现有代码摸底

- 文件路径：M01 已建立的后端 `raydata-server` 工程，包含若依框架核心、`ray_project` / `ray_scene_file` 两张业务表、RayProjectController CRUD 接口
- 类名：`RayProjectController` / `RayProjectService` / `RayProjectServiceImpl` / `RayProjectMapper`
- 当前行为：M01 的项目 CRUD 接口已实现，但权限校验未启用（任意登录用户均可访问所有项目）；登录页仅占位路由，无业务实现
- 存在问题：需要集成若依的 SysAuthController / SysLoginService，定制 JWT token 签发逻辑，并在 RayProjectService 中加入权限校验

### 3.2 参考实现

- 若依 RuoYi-Vue-Plus 5.x 官方仓库 `https://github.com/dromara/RuoYi-Vue-Plus`，认证授权模块在 `ruoyi-admin` 与 `ruoyi-framework` 内
- 若依自带 SysAuthController（登录/登出/获取用户信息）、SysLoginService、JwtTokenStore、SysPermissionService
- 约束：JWT Token 有效期 2 小时，refreshToken 有效期 7 天（与 M01 application.yml 配置一致）；密码 BCrypt 加盐哈希

## 4. 改造点

### 4.1 数据模型变更

**复用表**：

| 表名 | 来源 | 说明 |
|---|---|---|
| sys_user | 若依自带 | 用户表 |
| sys_role | 若依自带 | 角色表 |
| sys_menu | 若依自带 | 菜单表 |
| sys_user_role | 若依自带 | 用户-角色关联 |
| sys_role_menu | 若依自带 | 角色-菜单关联 |
| ray_project | M01 已建 | 大屏项目表（复用，无字段变更） |

**可选新建表**：

| 表名 | 说明 |
|---|---|
| project_member | 项目成员关联表，用于项目共享。如不实现分享功能可不建（V1.0 默认基于创建者权限，不强制建此表） |

**表结构详细设计**（可选，仅在实现分享功能时创建）：

```sql
-- 项目成员关联表（可选）
CREATE TABLE project_member (
  id           BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键',
  project_id   BIGINT NOT NULL COMMENT '项目 ID（ray_project.id）',
  user_id      BIGINT NOT NULL COMMENT '用户 ID（sys_user.id）',
  role         VARCHAR(20) NOT NULL DEFAULT 'viewer' COMMENT '成员角色：owner/viewer',
  created_at   DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  created_by   BIGINT COMMENT '创建人 ID',
  deleted      TINYINT DEFAULT 0 COMMENT '软删除'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='项目成员关联表';

CREATE UNIQUE INDEX uk_project_member ON project_member(project_id, user_id) WHERE deleted = 0;
CREATE INDEX idx_project_member_user ON project_member(user_id);
```

**初始化数据**（若依自带脚本提供，本卡不重复）：

```sql
-- 若依自带 sys_user/sys_role/sys_menu 初始化数据由 RuoYi-Vue-Plus 仓库提供
-- 本卡仅需执行可选的 project_member 表 DDL（如实现分享）
-- 并确保存在一个测试账号（admin/admin123，BCrypt 哈希存储）
```

### 4.2 API 设计

> 路径前缀 `/api/v1/`，响应格式 `{ code, msg, data }`，错误码体系见总纲 4.3。M01 已定义项目 CRUD 接口路径，本卡实现认证授权接口与项目权限校验。

#### POST /api/v1/auth/login

**描述**：用户名 + 密码登录，返回 JWT token + refreshToken

**认证**：无需 Token

**请求体**：
```json
{
  "username": "admin",
  "password": "admin123",
  "code": "",
  "uuid": ""
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| username | string | 是 | 1-50 字符 | 用户名 |
| password | string | 是 | 5-50 字符 | 密码明文（HTTPS 传输，后端 BCrypt 校验） |
| code | string | 否 | 5 字符 | 验证码（启用验证码时必填） |
| uuid | string | 否 | UUID | 验证码 UUID（与 code 配对） |

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "token": "eyJhbGciOiJIUzUxMiJ9...",
    "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
    "expiresIn": 7200,
    "userInfo": {
      "userId": 1,
      "username": "admin",
      "nickname": "管理员",
      "avatar": "",
      "roles": ["admin"],
      "permissions": ["*:*:*"]
    }
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 400 | 40001 | 参数缺失或格式错误 |
| 422 | 10003 | 用户名或密码错误 |
| 422 | 10004 | 验证码错误 |
| 422 | 10005 | 账号已禁用 |
| 429 | 10006 | 登录过于频繁，请稍后重试 |

#### POST /api/v1/auth/logout

**描述**：登出，注销当前 token

**认证**：Bearer Token（JWT）

**成功响应**（200）：
```json
{ "code": 200, "msg": "success", "data": null }
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证 |

#### POST /api/v1/auth/refresh

**描述**：使用 refreshToken 续期 token

**认证**：Bearer Token（refreshToken）

**请求体**：
```json
{ "refreshToken": "eyJhbGciOiJIUzUxMiJ9..." }
```

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "token": "eyJhbGciOiJIUzUxMiJ9...",
    "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
    "expiresIn": 7200
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10007 | refreshToken 失效或已过期 |

#### GET /api/v1/auth/userinfo

**描述**：获取当前登录用户信息（含角色与权限列表）

**认证**：Bearer Token（JWT）

**成功响应**（200）：
```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "userId": 1,
    "username": "admin",
    "nickname": "管理员",
    "avatar": "",
    "roles": ["admin"],
    "permissions": ["*:*:*"]
  }
}
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 401 | 10001 | 未认证 |

#### M01 项目 CRUD 接口的权限校验改造

M01 已定义 `POST/GET/PUT/DELETE /api/v1/projects`，本卡为其补充权限校验：

| 接口 | 权限标识 | 权限规则 |
|---|---|---|
| POST /api/v1/projects | `project:add` | 任意登录用户均可创建项目；自动设置 created_by 为当前用户 |
| GET /api/v1/projects | `project:list` | 仅返回当前用户创建的或被授权（project_member）的项目 |
| GET /api/v1/projects/{id} | `project:query` | 校验当前用户为项目创建者或成员，否则 10002 权限不足 |
| PUT /api/v1/projects/{id} | `project:edit` | 校验当前用户为项目创建者或 owner 成员 |
| DELETE /api/v1/projects/{id} | `project:remove` | 校验当前用户为项目创建者 |

**权限不足错误**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 403 | 10002 | 权限不足 |

#### POST /api/v1/projects/{id}/share（可选）

**描述**：生成项目分享链接或添加项目成员（仅 owner 可调用）

**认证**：Bearer Token（JWT）

**请求体**（添加成员模式）：
```json
{
  "userId": 2,
  "role": "viewer"
}
```

**请求字段说明**：

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|
| userId | long | 是 | 必须是有效 sys_user.id | 被分享用户 ID |
| role | string | 是 | owner/viewer 之一 | 成员角色 |

**成功响应**（200）：
```json
{ "code": 200, "msg": "success", "data": { "projectId": 1, "userId": 2, "role": "viewer" } }
```

**错误响应**：

| 状态码 | 错误码 | 说明 |
|---|---|---|
| 403 | 10002 | 仅 owner 可分享 |
| 404 | 20001 | 项目不存在 |
| 422 | 10008 | 用户已是成员 |

### 4.3 核心类/组件设计

**后端**：

| 类名 | 类型 | 职责 |
|---|---|---|
| RayAuthController | Controller | 登录/登出/刷新/用户信息接口（基于若依 SysAuthController 定制） |
| RayAuthService | Service | 认证业务逻辑（封装若依 SysLoginService + JwtTokenStore） |
| RayAuthServiceImpl | Service Impl | 业务实现 |
| RayTokenService | Service | Token 签发/校验/续期/注销（基于若依 TokenService 定制） |
| RayPermissionService | Service | 项目权限校验：用户是否可访问/编辑/删除指定项目 |
| RayProjectServiceImpl | Service Impl | 改造 M01 实现：在 CRUD 中加入权限校验逻辑 |
| ProjectMember | Entity | （可选）project_member 表实体 |
| ProjectMemberMapper | Mapper | （可选）数据访问 |
| JwtAuthEntryPoint | Component | 未认证请求统一返回 401 |
| JwtAccessDeniedHandler | Component | 权限不足请求统一返回 403 |

**前端**：

| 组件名 | 类型 | 职责 |
|---|---|---|
| LoginView.vue | Page | 登录页（用户名/密码表单 + 验证码 + 提交） |
| stores/user.ts | Store | 当前用户状态：token/refreshToken/userInfo + login/logout/refreshToken action |
| router/guard.ts | Module | 路由守卫：beforeEach 检查 token + meta.permissions 权限 |
| utils/request.ts | Module | 改造 M01 实现：拦截 401 时尝试 refreshToken，失败跳转登录 |
| api/auth.ts | Module | 认证相关 API 封装 |
| api/project.ts | Module | 项目相关 API 封装（含权限错误处理） |

**前端 stores/user.ts 关键骨架**：

```ts
export const useUserStore = defineStore('user', () => {
  const token = ref(localStorage.getItem('token') || '');
  const refreshToken = ref(localStorage.getItem('refreshToken') || '');
  const userInfo = ref<UserInfo | null>(null);

  async function login(payload: LoginParams) { /* 调用 auth.login，存 token */ }
  async function logout() { /* 调用 auth.logout，清 token */ }
  async function fetchUserInfo() { /* 调用 auth.userinfo */ }
  async function doRefreshToken() { /* 调用 auth.refresh */ }

  return { token, refreshToken, userInfo, login, logout, fetchUserInfo, doRefreshToken };
});
```

**前端路由守卫关键骨架**：

```ts
router.beforeEach(async (to, from, next) => {
  const userStore = useUserStore();
  if (to.path === '/login') {
    if (userStore.token) return next('/');
    return next();
  }
  if (!userStore.token) return next({ path: '/login', query: { redirect: to.fullPath } });
  if (!userStore.userInfo) await userStore.fetchUserInfo();
  if (to.meta.permissions && !hasPermission(userStore.userInfo.permissions, to.meta.permissions)) {
    return next({ path: '/403' });
  }
  next();
});
```

### 4.4 配置变更

```yaml
# application.yml（在 M01 基础上补充/确认）
security:
  # 排除认证拦截的路径（登录、健康检查、静态资源）
  excludes:
    - /api/v1/auth/login
    - /api/v1/auth/refresh
    - /actuator/**

# 限流（基于 Redis）
rate-limiter:
  login:
    max-attempts: 5
    window-seconds: 60
  api:
    max-attempts: 100
    window-seconds: 60
```

### 4.5 依赖变更

**后端**（基于若依 RuoYi-Vue-Plus 5.x 自带依赖，无需新增）：
- `spring-boot-starter-security`（若依自带）
- `jjwt`（若依自带，版本由父 POM 管理）
- `spring-boot-starter-data-redis`（若依自带，用于 token 缓存与限流）

**前端**（基于 M01 依赖，无需新增）：
- 已包含 `pinia` / `vue-router` / `axios` / `element-plus`，本卡仅新增业务代码

## 5. 执行清单

> 最小执行单元，每项完成后必须立即验证（编译/运行/功能验证），验证通过后才允许进入下一项。验证方式与结果写入第 8 节执行日志。

- [ ] 1. 确认若依 sys_user/sys_role/sys_menu 表已初始化，存在测试账号 admin/admin123，验证 mysql 查询返回数据
- [ ] 2. 后端封装 RayAuthController：实现 POST /api/v1/auth/login（用户名+密码 → JWT token + refreshToken），验证 curl 登录返回 token
- [ ] 3. 后端实现 POST /api/v1/auth/logout，验证 curl 携带 token 调用登出后 token 失效
- [ ] 4. 后端实现 POST /api/v1/auth/refresh，验证 curl 用 refreshToken 续期成功
- [ ] 5. 后端实现 GET /api/v1/auth/userinfo，验证 curl 返回用户信息 + 角色 + 权限列表
- [ ] 6. 后端实现 RayPermissionService：项目权限校验逻辑（创建者/成员），验证单元测试覆盖
- [ ] 7. 后端改造 RayProjectServiceImpl：在 GET 列表/详情/更新/删除中加入权限校验，验证非授权用户访问返回 10002
- [ ] 8. 后端实现 JwtAuthEntryPoint 与 JwtAccessDeniedHandler：统一 401/403 响应格式符合总纲 4.3，验证响应为 `{ code: 10001/10002, msg, data: null }`
- [ ] 9. 后端配置 API 限流（登录 5次/分钟、其他 100次/分钟，基于 Redis），验证超过阈值返回 10006
- [ ] 10. （可选）后端创建 project_member 表 + 实体 + Mapper + POST /api/v1/projects/{id}/share 接口（如不实现分享可跳过，记录到第 7.1 节）
- [ ] 11. 前端完善 LoginView.vue：用户名/密码表单 + 验证码 + 提交，验证错误提示符合规范
- [ ] 12. 前端完善 stores/user.ts：login/logout/refreshToken/fetchUserInfo action，验证登录后 userInfo 正确存储
- [ ] 13. 前端实现 router/guard.ts：beforeEach 检查 token + meta.permissions，验证未登录访问受保护路由跳转 `/login?redirect=...`
- [ ] 14. 前端改造 utils/request.ts：拦截 401 时尝试 refreshToken，refreshToken 失败跳转登录，验证 token 过期自动刷新
- [ ] 15. 前端封装 api/auth.ts 与 api/project.ts，验证调用符合 M01 接口设计
- [ ] 16. 集成联调：前端登录页 → 后端登录 → 跳转首页 → 调用项目列表接口（仅返回当前用户项目）
- [ ] 17. 单元测试覆盖率 ≥ 80%（后端 RayAuthService / RayPermissionService 关键方法）
- [ ] 18. 回归验证：M01 脚手架功能不破坏（项目 CRUD 在登录态下可正常使用）
- [ ] 19. 在第 8 节执行日志记录实测结论，将看板状态改为 🟩

## 6. 验收标准

- [ ] 所有执行清单项完成
- [ ] 登录接口 POST /api/v1/auth/login 符合设计（入参、出参含 token/refreshToken/userInfo、错误码）
- [ ] 登出接口 POST /api/v1/auth/logout 调用后 token 失效
- [ ] 刷新 token 接口 POST /api/v1/auth/refresh 可成功续期
- [ ] 用户信息接口 GET /api/v1/auth/userinfo 返回角色与权限列表
- [ ] 项目 CRUD 接口（M01 已定义）加入权限校验：非授权用户访问返回 10002
- [ ] 401/403 统一响应格式符合总纲 4.3
- [ ] API 限流生效（登录 5次/分钟、其他 100次/分钟）
- [ ] 前端登录页可正常登录，错误码提示人可读
- [ ] 前端路由守卫：未登录访问受保护路由跳转登录；权限不足跳转 403
- [ ] 前端 axios 拦截器：token 过期自动 refreshToken，失败跳转登录
- [ ] 数据库 sys_user/sys_role/sys_menu 表存在（若依自带），project_member 表（如实现）结构符合设计
- [ ] 单元测试覆盖率 ≥ 80%
- [ ] 集成测试通过（端到端登录 + 项目列表权限过滤）
- [ ] 回归验证通过（M01 脚手架功能不破坏）
- [ ] 代码符合项目规范（命名、风格、注释）
- [ ] 安全要求满足（BCrypt 密码、JWT 有效期、限流、SQL 注入防护）
- [ ] 执行日志完整，所有验证结论已记录
- [ ] 文档与代码差异已回写到第 7 节（如有）

## 7. 风险与决策记录

### 7.1 风险与应对

| 风险 | 严重程度 | 应对方案 |
|---|---|---|
| 若依自带 SysAuthController 路径与本项目 `/api/v1/auth/*` 不一致 | 中 | 不直接复用若依 Controller，新建 RayAuthController，内部调用若依 SysLoginService / TokenService，避免路径冲突 |
| 若依 TokenService 与本项目 JWT 配置（2 小时有效期）不一致 | 中 | 重写 RayTokenService，使用 M01 application.yml 中的 `jwt.secret` / `jwt.expiration` 配置，与本项目一致 |
| 前端 refreshToken 并发请求导致多次刷新 | 中 | 在 utils/request.ts 内增加 refreshToken 互斥锁（Promise 缓存），多个 401 请求复用同一次刷新结果 |
| 项目权限校验遗漏某接口导致越权 | 高 | 在 RayProjectServiceImpl 内统一拦截 + 单元测试覆盖每个接口；用 AOP 或在 Service 入口校验，不依赖 Controller |
| project_member 表设计可能影响 V2.0 协作编辑 | 低 | V1.0 仅实现 owner/viewer 两级；V2.0 可扩展字段（如编辑权限粒度） |
| 验证码功能私有化部署环境可能无需 | 低 | 验证码作为可配置项 `login.captcha.enabled`，私有化默认关闭，公网部署开启 |
| 若依 sys_user/sys_menu 初始化脚本与本项目表名前缀冲突 | 低 | 若依使用 sys_ 前缀，本项目业务表使用 ray_ 前缀，无冲突；菜单数据中插入本项目菜单（如项目列表、3D 编辑器、大屏编辑器） |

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

- 2026-xx-xx 开工。执行顺序：清单 1→2→3→...→19
- 2026-xx-xx 清单 1 完成：若依系统表确认（验证：admin/admin123 可查到，BCrypt 哈希正确）
- 2026-xx-xx 清单 2 完成：登录接口（验证：curl 返回 token + refreshToken + userInfo）
- 2026-xx-xx 清单 7 完成：项目权限校验（验证：非授权用户访问返回 10002）
- 2026-xx-xx 清单 13 完成：路由守卫（验证：未登录访问 `/` 跳转 `/login?redirect=/`）
- 2026-xx-xx 清单 14 完成：axios 401 拦截与 refreshToken（验证：token 过期自动刷新，refreshToken 失效跳转登录）
- 2026-xx-xx 清单 16 完成：端到端联调（验证：登录 → 首页 → 项目列表仅显示当前用户项目）
- 2026-xx-xx 清单 10 跳过：project_member 表与分享接口本期不实现（已记录到第 7.1 节，V2.0 再做）
- 2026-xx-xx 发现文档与代码差异：...（已回写到第 7.2 节，并更新第 4 节/第 5 节）
- 2026-xx-xx 阻塞：...（已记录到第 7.3 节，状态转 🟥）
- 2026-xx-xx 阻塞解除：...（状态恢复 🟨）
- 2026-xx-xx 模块卡验收：...（验收标准 X/X 通过，回归验证通过，看板转 🟩）
