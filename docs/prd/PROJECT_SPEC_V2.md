# 辰光 Agent 平台 — 需求文档（PRD）V2.0

| 项 | 内容 |
|---|---|
| 文档编号 | CG-PRD-002 |
| 文档版本 | V2.0 |
| 基线文档 | `docs/PROJECT_SPEC.md`（V1） |
| 编写日期 | 2026-12-17 |
| 文档状态 | 待评审（已通过编写者自审，待业务方评审） |
| 本次变更主题 | ① 落地 RBAC：认证（登录）与授权（接口级权限校验）；② 智能助手（二期规划，本期不实现） |

---

## 一、背景与目标

### 1.1 项目现状（截至 V2 编写时）

项目采用前后端分离架构：后端 Python 3.13 + FastAPI（`src/`），前端 React 19 + TypeScript + Vite（`app/`），本地开发默认 SQLite + fakeredis，可选 Docker 提供 MySQL/Redis/MinIO。Agent、模型、Prompt、知识库、工具等业务模块的前后端已实现并完成手工功能测试（注：`test/` 下目前仅有 JWT、密码、文件上传的示例测试，尚无业务模块自动化测试）。

与本次需求直接相关的现状如下：

| 能力 | 现状 | 说明 |
|---|---|---|
| 用户/角色/权限数据模型 | ✅ 已实现 | `users`、`roles`、`permissions` 三张主表 + `user_roles`、`role_permissions` 两张关联表；`users.is_superuser` 字段已存在 |
| 登录（认证） | ✅ 已实现 | `POST /api/v1/auth/login`：图形验证码 → 用户名/密码（bcrypt）→ 签发 JWT（HS256，30 分钟）；前端登录页、`AuthGuard`、`tokenStorage` 与请求头自动注入均已接通 |
| 用户/角色/权限管理接口 | ✅ 已实现 | 角色、权限两套完整 CRUD；用户模块提供创建/删除/列表/搜索/详情/角色分配（无用户信息更新接口）；三模块合计 20 个路由 |
| 接口登录校验 | ❌ 基本缺失 | 除 `POST /knowledge-bases/{kb_id}/documents` 外，所有接口均可匿名访问 |
| 接口权限校验（授权） | ❌ 缺失 | 权限数据只被管理页面读写，没有任何接口依据权限放行或拒绝；`is_superuser` 字段未被任何业务逻辑读取 |
| 前端权限展示控制 | ❌ 缺失 | 登录后仅保存 token；菜单、路由、按钮不区分权限 |
| 鉴权错误语义 | ⚠️ 不一致 | 后端 `BizException` 一律返回 HTTP 200；前端只在 HTTP 401 时清理 token 并跳转登录，导致 token 过期后前端不会跳转登录页 |
| JWT 密钥管理 | ⚠️ 风险 | 密钥硬编码在 `src/utils/jwt_utils.py`，有效期固定 30 分钟，未走 `.env` 配置 |

### 1.2 问题陈述

当前平台只有"能登录的人"和"不能登录的人"两种区分：任何登录用户（甚至未登录用户）都能调用全部接口、修改角色与权限。RBAC 的数据模型和登录能力已经就绪，但**授权没有真正执行**——"用户拥有某角色/权限"还只是一个管理页面里的展示概念，并不能拦住操作。

### 1.3 V2 目标

1. **认证**：保持现有登录流程不变，统一登录态校验与错误语义，让"未登录 / token 无效或过期"在所有接口上稳定返回 401。
2. **授权**：建立统一的接口级权限校验层：每次请求校验"当前用户是否拥有调用该接口所需的权限"，无权限返回 403；超级管理员放行；权限变更实时生效。
3. **前端配套**：前端根据当前用户的权限码控制菜单、路由和操作按钮的可见性，并区分处理 401（去登录）与 403（提示无权限）。
4. **智能助手**：在 PRD 中明确二期规划范围、入口与预留约定，本期不写代码。

### 1.4 范围

**本期（V2.0）纳入**：
- 登录（认证）流程的保持与语义统一（401 语义、JWT 配置化、`/users/me` 返回角色与权限码）。
- 全接口登录保护 + 接口级权限校验（`require_permission` 声明式依赖）+ 超管放行 + 通配符匹配。
- 权限点清单、预置角色权限与初始化/升级脚本。
- 前端 401/403 处理、权限上下文、菜单/路由/按钮显隐控制。
- 自动化测试（依赖/通配符/401/403/路由覆盖）。

**后续（本期不实现）**：
- 智能助手（第 4.5 节，仅规划与预留）。
- 数据级权限（只能操作本人/本部门创建的资源，即方案 B）。
- 对话日志、数据统计、API Key、审计日志、告警规则、系统配置等尚无后端实现的模块（前端现有 Mock 页面保持现状）。

**明确不做（非目标）**：
- OAuth2/SSO/第三方登录、刷新令牌（refresh token）、服务端登出黑名单。
- 密码强度策略、找回密码、修改密码、登录失败锁定、多因素认证。
- 前端 Mock 数据层的权限改造（Mock 模式继续免权限直接可用）。
- 权限的缓存与失效机制（本期直接实时查库，详见 FR-AZ-04）。

---

## 二、术语与角色模型

| 术语 | 含义 |
|---|---|
| 认证（Authentication） | 确认"你是谁"，即登录与 token 校验 |
| 授权（Authorization） | 判断"你能做什么"，即当前用户是否拥有操作某资源的权限 |
| 权限点（Permission） | 一个 `资源:动作` 格式的编码，例如 `agent:create` |
| 角色（Role） | 一组权限点的集合，例如 `admin`、`operator` |
| 超级管理员 | `users.is_superuser = true` 的用户，拥有全部权限，不受权限点限制 |
| 公开接口 | 无需登录即可访问的接口（登录、验证码、健康检查） |
| 受保护接口 | 除公开接口外的全部 `/api/v1` 接口 |

**RBAC 模型**（沿用现有表结构，不做变更）：

```
Users ──M:N──> Roles ──M:N──> Permissions
       (user_roles)     (role_permissions)
```

- 一个用户可拥有多个角色；一个角色可包含多个权限点。
- 用户的权限集合 = 其所有角色包含的权限点的并集。
- `is_superuser = true` 的用户视为拥有 `*`（全部权限）。

---

## 三、权限模型规范

### 3.1 权限编码规范

- 格式：`资源:动作`（小写英文，冒号分隔），如 `agent:create`、`user:delete`。
- 存在子资源时使用三段式：`资源:子资源:动作`，如 `knowledge:document:upload`。
- 通配权限：`资源:*` 表示该 `资源:` 前缀下的全部权限点（包含其子资源权限点），如：
  - `agent:*` 覆盖 `agent:list`、`agent:create`、`agent:update`、`agent:delete`、`agent:operate`、`agent:publish`；
  - `knowledge:*` 覆盖 `knowledge:list` 以及 `knowledge:document:upload`、`knowledge:segment:update` 等子资源权限点；
  - `knowledge:document:*` 只覆盖 `knowledge:document:` 前缀下的权限点，不包括 `knowledge:list`。
- `*` 为全局通配，仅供超级管理员语义使用（也可作为普通权限点分配给角色，效果等同超管）。

### 3.2 权限匹配规则

校验"用户是否拥有所需权限 `required`"时，用户拥有的任一权限码 `owned` 满足以下任一条件即通过：

1. `owned == required`（精确匹配）；
2. `owned == "*"`（全局通配）；
3. `owned` 以 `":*"` 结尾，且 `required` 以 `owned` 去掉末尾 `"*"` 后的字符串为前缀（前缀匹配）。

匹配规则实现为纯函数（建议位置 `src/core/permissions.py` 或 `src/core/deps.py`），便于单元测试。

### 3.3 权限点清单

下表为本期需要落库的全部权限点（`init_data.py` 中的 `PERM_DEFS` 按此全量替换）。ID 由数据库自增生成，代码中只以 `code` 为准。

| 模块 | 权限码 | 名称 | 说明 |
|---|---|---|---|
| 用户 | `user:list` | 查看用户 | 用户列表、详情、搜索、查看用户角色 |
| 用户 | `user:create` | 创建用户 | 创建用户 |
| 用户 | `user:delete` | 删除用户 | 删除用户 |
| 用户 | `user:assign_role` | 分配用户角色 | 给用户分配角色 |
| 角色 | `role:list` | 查看角色 | 角色列表、详情、搜索 |
| 角色 | `role:create` | 创建角色 | 创建角色 |
| 角色 | `role:update` | 修改角色 | 更新角色基本信息 |
| 角色 | `role:delete` | 删除角色 | 删除角色 |
| 角色 | `role:assign_permission` | 分配角色权限 | 给角色分配权限 |
| 权限 | `permission:list` | 查看权限 | 权限列表、详情、搜索 |
| 权限 | `permission:create` | 创建权限 | 创建权限 |
| 权限 | `permission:update` | 修改权限 | 更新权限名称/描述 |
| 权限 | `permission:delete` | 删除权限 | 删除权限 |
| 供应商 | `provider:list` | 查看供应商 | 供应商列表、详情 |
| 供应商 | `provider:create` | 创建供应商 | 创建供应商 |
| 供应商 | `provider:update` | 修改供应商 | 更新供应商 |
| 供应商 | `provider:delete` | 删除供应商 | 删除供应商 |
| 供应商 | `provider:test` | 测试供应商连接 | 测试连接 |
| 模型 | `model:list` | 查看模型 | 模型列表、详情 |
| 模型 | `model:create` | 添加模型 | 添加模型 |
| 模型 | `model:update` | 修改模型 | 更新模型 |
| 模型 | `model:delete` | 删除模型 | 删除模型 |
| Prompt | `prompt:list` | 查看 Prompt | Prompt 列表、详情、版本列表 |
| Prompt | `prompt:create` | 创建 Prompt | 创建 Prompt |
| Prompt | `prompt:update` | 修改 Prompt | 更新 Prompt |
| Prompt | `prompt:delete` | 删除 Prompt | 删除 Prompt |
| Prompt | `prompt:publish` | 发布/回滚 Prompt | 发布新版本、回滚版本 |
| 知识库 | `knowledge:list` | 查看知识库 | 知识库列表/详情、文档列表、分段列表、文档分段 |
| 知识库 | `knowledge:create` | 创建知识库 | 创建知识库 |
| 知识库 | `knowledge:update` | 修改知识库 | 更新基本信息、更新分段/检索配置 |
| 知识库 | `knowledge:delete` | 删除知识库 | 删除知识库 |
| 知识库 | `knowledge:document:upload` | 上传文档 | 上传文档 |
| 知识库 | `knowledge:document:delete` | 删除文档 | 删除文档 |
| 知识库 | `knowledge:document:retry` | 重试文档处理 | 重试失败文档 |
| 知识库 | `knowledge:segment:update` | 编辑分段 | 编辑分段 |
| 知识库 | `knowledge:segment:delete` | 删除分段 | 删除分段 |
| 知识库 | `knowledge:retrieval_test` | 检索测试 | 检索测试 |
| 工具 | `tool:list` | 查看工具 | 工具列表、详情 |
| 工具 | `tool:create` | 注册工具 | 注册工具 |
| 工具 | `tool:update` | 修改工具 | 更新工具 |
| 工具 | `tool:delete` | 删除工具 | 删除工具 |
| 工具 | `tool:enable` | 启用/禁用工具 | 启用、禁用工具 |
| 工具 | `tool:test` | 测试工具 | 测试工具 |
| Agent | `agent:list` | 查看 Agent | Agent 列表、详情、版本列表 |
| Agent | `agent:create` | 创建 Agent | 创建 Agent |
| Agent | `agent:update` | 修改 Agent | 更新 Agent |
| Agent | `agent:delete` | 删除 Agent | 删除 Agent |
| Agent | `agent:operate` | 启停 Agent | 启动、停止 Agent |
| Agent | `agent:publish` | 发布/回滚 Agent | 发布版本、回滚版本 |

> 说明：现有种子数据里的 `user:update`、`role:assign` 与上表命名不一致且部分没有对应接口，升级时按上表统一替换（不再保留旧编码）。二期预留权限点：`assistant:use`（见 4.5 节），本期不落库。

### 3.4 预置角色与初始权限

| 角色 code | 角色名称 | 初始权限 | 说明 |
|---|---|---|---|
| `admin` | 管理员 | 上表全部权限点 | 预置管理员用户 `admin` 同时 `is_superuser = true` |
| `operator` | 运营人员 | `user:list`、`role:list`、`permission:list`、`agent:list`、`model:list`、`provider:list`、`prompt:list`、`knowledge:list`、`tool:list` | 只读查看，不能增删改；实施时可按业务需要调整，但 PRD 以本表为默认值 |

> 业务管理员在管理页面调整角色权限后，立即生效（FR-AZ-04），无需重新登录。

---

## 四、功能需求

### 4.1 认证（登录）

#### FR-AUTH-01 登录流程（保持现有行为）

- 接口：`GET /api/v1/captcha` 获取验证码（公开）；`POST /api/v1/auth/login` 登录（公开）。
- 请求体：`{ username, password, captcha_key, captcha_code }`；响应：`{ access_token, token_type: "bearer" }`。
- 处理顺序：校验验证码（Redis，5 分钟有效）→ 查用户 → 校验启用状态 → 校验密码（bcrypt）→ 更新 `last_login` → 签发 JWT。
- 登录失败属于业务失败（验证码错误、用户不存在、密码错误、账号禁用），**保持现有约定：HTTP 200 + body `code != 200`**，前端据此提示错误。本期不改变这些业务错误码。
- 登录成功后前端保存 token（`localStorage: access_token`），后续请求由 `apiClient` 自动附加 `Authorization: Bearer <token>`。

#### FR-AUTH-02 当前用户信息与权限码

- 接口：`GET /api/v1/users/me`（仅需登录，不需要任何权限点）。
- 响应 `data` 字段：

```json
{
  "id": 1,
  "username": "admin",
  "email": "admin@example.com",
  "is_active": true,
  "is_superuser": true,
  "roles": [{ "id": 1, "code": "admin", "name": "管理员", "description": "..." }],
  "permissions": ["agent:list", "agent:create", "..."]
}
```

- `permissions` 为当前用户所有角色权限码去重后的列表（字符串数组，按字典序排序）；**不展开通配符**，原样返回角色上配置的权限码（如 `agent:*`）。超级管理员额外在列表末尾或开头返回 `"*"`（实现上：超管直接返回 `["*"]`，前端与后端都按全局通配处理）。
- `roles` 只返回角色基本信息（id、code、name、description），不嵌套权限列表，避免响应过大。
- 新增 Pydantic 响应模型（如 `CurrentUserRead`），不改变现有 `UserRead` 对列表接口的语义；现有 `GET /users/me` 返回结构在本需求下扩展。

#### FR-AUTH-03 登录态校验与 401 语义

- 所有受保护接口通过依赖注入获取当前用户；出现以下任一情况返回 **HTTP 401**，响应 body 仍为 `{"code": 401, "message": "...", "data": null}`：
  - 请求头缺少 token 或格式不是 `Bearer <token>`；
  - token 签名错误、格式非法或已过期；
  - token 中 `sub` 对应用户不存在；
  - 用户已被禁用（`is_active = false`）。
- 前端 `apiClient` 收到 HTTP 401 时：清除本地 token 并跳转 `/login`（现已实现，保持）。
- JWT 过期时间与密钥：
  - JWT 密钥与有效期移入配置（`src/core/config.py`，环境变量 `JWT_SECRET_KEY`、`JWT_EXPIRE_MINUTES`），`.env.example` 补充示例；未配置时使用开发默认值（默认密钥沿用它当前硬编码在 `src/utils/jwt_utils.py` 中的值，确保已有 `.env` 与已签发 token 行为不变；配置项注释中注明生产环境必须覆盖）。
  - 默认有效期保持 30 分钟。
  - 为兼容现有 `.env`，配置项提供默认值，无需强制修改 `.env` 即可启动。

#### FR-AUTH-04 登出（前端行为）

- 前端退出登录继续调用 `authService.logout()`：清除本地 token 与权限缓存并跳转 `/login`。
- 不做服务端 token 吊销/黑名单；已签发 token 在过期前仍可被使用（在"非目标"中说明）。

### 4.2 授权（接口级权限校验）

#### FR-AZ-01 全接口登录保护

- 除以下公开接口外，所有 `/api/v1/**` 接口必须要求登录：
  - `GET /api/v1/captcha`
  - `POST /api/v1/captcha`（验证验证码）
  - `POST /api/v1/auth/login`
  - `GET /health`（非 `/api/v1` 前缀，健康检查）
- 实现采用路由/接口显式声明（见 6.2），并新增**路由覆盖测试**：遍历 `app.routes`，断言除公开白名单外每个 `/api/v1` 接口都声明了登录依赖或权限依赖。

#### FR-AZ-02 接口权限校验（声明式依赖）

- 在 `src/core/deps.py` 提供依赖工厂：

```python
def require_permission(code: str):
    """返回一个 FastAPI 依赖：校验当前用户拥有权限 code。"""
    async def dependency(current_user: User = Depends(get_current_user)) -> User:
        ...
    return dependency
```

- 接口通过 `dependencies=[Depends(require_permission("agent:create"))]` 或参数依赖声明所需权限。
- 校验逻辑：
  1. 调用 `get_current_user` 获取当前用户（未登录/过期 → 401，FR-AUTH-03）；
  2. 若 `current_user.is_superuser` 为真 → 放行；
  3. 收集用户权限码：遍历 `current_user.roles` → 每个 `role.permissions` 的 `code`（`lazy="selectin"` 已立即加载）；
  4. 按 3.2 节匹配规则判断是否满足所需权限；
  5. 不满足 → 抛出带 HTTP 403 的业务异常（响应 body `{"code": 403, "message": "无权限执行该操作", "data": null}`，**HTTP 状态码为 403**）。
- 一个接口只声明一个所需权限；若接口同时需要多个权限，拆分为多次 `Depends(require_permission(...))`。

#### FR-AZ-03 超级管理员

- `is_superuser = true` 的用户无需分配任何角色权限即可调用所有受保护接口。
- `/users/me` 对超管返回 `permissions: ["*"]`。
- 前端判断权限时：`is_superuser === true` 或 `permissions` 含 `"*"` 视为拥有全部权限。

#### FR-AZ-04 权限变更实时生效

- 权限判断每次请求实时读取数据库（用户 → 角色 → 权限），不把权限列表写入 JWT，不使用缓存。
- 后果：管理员给角色增删权限、给用户调整角色后，下一次请求立即按新权限校验，无需用户重新登录。
- 说明：该实现每请求会查询用户、角色、权限（现有 `User.roles`、`Role.permissions` 均为 `lazy="selectin"`，固定 3 条 SQL）；在项目当前规模下可接受，暂不引入缓存。

#### FR-AZ-05 鉴权错误响应语义

- 扩展 `BizException`，增加可选参数 `http_status: int = 200`；全局异常处理器使用 `exc.http_status` 作为 HTTP 状态码，body 保持 `{code, message, data}` 不变。
- 约定：
  - 未登录 / token 无效或过期 / 用户不存在或已禁用：HTTP 401，body `code = 401`（由 `get_current_user` 抛出时指定 `http_status=401`）。
  - 已登录但无权限：HTTP 403，body `code = 403`。
  - 其他业务异常（参数错误、资源不存在、验证码错误等）：保持 HTTP 200，body `code` 为业务错误码，**不改变现有接口行为**。
- 后端不允许直接返回 403 以外的拒绝方式（例如 HTTP 200 + code 403）来表述无权限。

#### FR-AZ-06 接口权限矩阵

以下路径均省略 `/api/v1` 前缀；`*` 表示"仅需登录、无需权限点"。

**公开接口（无需登录）**

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查 |
| GET | `/captcha` | 获取验证码 |
| POST | `/captcha` | 校验验证码 |
| POST | `/auth/login` | 登录 |

**用户 `/users`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/users/me` | *（仅登录） |
| POST | `/users` | `user:create` |
| GET | `/users/search` | `user:list` |
| GET | `/users` | `user:list` |
| GET | `/users/{user_id}` | `user:list` |
| GET | `/users/{user_id}/roles` | `user:list` |
| PUT | `/users/{user_id}/roles` | `user:assign_role` |
| DELETE | `/users/{user_id}` | `user:delete` |

**角色 `/roles`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/roles/search` | `role:list` |
| GET | `/roles/` | `role:list` |
| GET | `/roles/{role_id}` | `role:list` |
| POST | `/roles` | `role:create` |
| PUT | `/roles/{role_id}` | `role:update` |
| DELETE | `/roles/{role_id}` | `role:delete` |
| PUT | `/roles/{role_id}/permissions` | `role:assign_permission` |

**权限 `/permissions`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/permissions/search` | `permission:list` |
| GET | `/permissions/` | `permission:list` |
| GET | `/permissions/{permission_id}` | `permission:list` |
| POST | `/permissions` | `permission:create` |
| PUT | `/permissions/{permission_id}` | `permission:update` |
| DELETE | `/permissions/{permission_id}` | `permission:delete` |

**供应商 `/providers`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/providers` | `provider:list` |
| GET | `/providers/{provider_id}` | `provider:list` |
| POST | `/providers` | `provider:create` |
| PUT | `/providers/{provider_id}` | `provider:update` |
| DELETE | `/providers/{provider_id}` | `provider:delete` |
| POST | `/providers/{provider_id}/test` | `provider:test` |

**模型 `/models`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/models` | `model:list` |
| GET | `/models/{model_id}` | `model:list` |
| POST | `/models` | `model:create` |
| PUT | `/models/{model_id}` | `model:update` |
| DELETE | `/models/{model_id}` | `model:delete` |

**Prompt `/prompts`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/prompts` | `prompt:list` |
| GET | `/prompts/{prompt_id}` | `prompt:list` |
| GET | `/prompts/{prompt_id}/versions` | `prompt:list` |
| POST | `/prompts` | `prompt:create` |
| PUT | `/prompts/{prompt_id}` | `prompt:update` |
| DELETE | `/prompts/{prompt_id}` | `prompt:delete` |
| POST | `/prompts/{prompt_id}/publish` | `prompt:publish` |
| POST | `/prompts/{prompt_id}/rollback` | `prompt:publish` |

**知识库 `/knowledge-bases`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/knowledge-bases` | `knowledge:list` |
| GET | `/knowledge-bases/{kb_id}` | `knowledge:list` |
| GET | `/knowledge-bases/{kb_id}/documents` | `knowledge:list` |
| GET | `/knowledge-bases/{kb_id}/documents/{doc_id}/segments` | `knowledge:list` |
| GET | `/knowledge-bases/{kb_id}/segments` | `knowledge:list` |
| POST | `/knowledge-bases` | `knowledge:create` |
| PUT | `/knowledge-bases/{kb_id}` | `knowledge:update` |
| PUT | `/knowledge-bases/{kb_id}/config` | `knowledge:update` |
| DELETE | `/knowledge-bases/{kb_id}` | `knowledge:delete` |
| POST | `/knowledge-bases/{kb_id}/documents` | `knowledge:document:upload` |
| DELETE | `/knowledge-bases/{kb_id}/documents/{doc_id}` | `knowledge:document:delete` |
| POST | `/knowledge-bases/{kb_id}/documents/{doc_id}/retry` | `knowledge:document:retry` |
| PUT | `/knowledge-bases/{kb_id}/segments/{seg_id}` | `knowledge:segment:update` |
| DELETE | `/knowledge-bases/{kb_id}/segments/{seg_id}` | `knowledge:segment:delete` |
| POST | `/knowledge-bases/{kb_id}/retrieval-test` | `knowledge:retrieval_test` |

**工具 `/tools`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/tools` | `tool:list` |
| GET | `/tools/{tool_id}` | `tool:list` |
| POST | `/tools` | `tool:create` |
| PUT | `/tools/{tool_id}` | `tool:update` |
| DELETE | `/tools/{tool_id}` | `tool:delete` |
| POST | `/tools/{tool_id}/enable` | `tool:enable` |
| POST | `/tools/{tool_id}/disable` | `tool:enable` |
| POST | `/tools/{tool_id}/test` | `tool:test` |

**Agent `/agents`**

| 方法 | 路径 | 所需权限 |
|---|---|---|
| GET | `/agents` | `agent:list` |
| GET | `/agents/{agent_id}` | `agent:list` |
| GET | `/agents/{agent_id}/versions` | `agent:list` |
| POST | `/agents` | `agent:create` |
| PUT | `/agents/{agent_id}` | `agent:update` |
| DELETE | `/agents/{agent_id}` | `agent:delete` |
| POST | `/agents/{agent_id}/start` | `agent:operate` |
| POST | `/agents/{agent_id}/stop` | `agent:operate` |
| POST | `/agents/{agent_id}/publish` | `agent:publish` |
| POST | `/agents/{agent_id}/rollback` | `agent:publish` |

> 现有知识库上传接口 `POST /knowledge-bases/{kb_id}/documents` 已注入 `user: User = Depends(get_current_user)`，并把 `str(user.id)` 作为 `current_user` 传给 Service 记录上传人。改造时保留 `user` 参数，并在同一接口追加 `knowledge:document:upload` 权限校验（例如在 `dependencies=[Depends(require_permission("knowledge:document:upload"))]` 中声明），不要重复声明两次登录依赖。

### 4.3 前端权限适配

#### FR-FE-01 401 / 403 处理

- `apiClient.handleResponse` 保持：HTTP 401 → 清除 token、跳转 `/login`。
- 新增：HTTP 403 → **不**清除 token、不跳转登录；抛出可识别的错误（如 `ApiError`，携带 `status: 403` 与后端 `message`），由页面/全局提示"无权限执行该操作"。
- 其他 HTTP 错误与业务错误码处理保持现状。

#### FR-FE-02 权限上下文

- 登录成功后（及页面刷新后）调用 `GET /users/me` 获取当前用户、角色、`is_superuser`、`permissions`，存入前端全局状态（React Context，例如 `AuthContext` / `usePermission`，不引入新的状态管理库）。
- 暴露统一判断方法：`hasPermission(code: string): boolean`，规则与后端一致：
  - `is_superuser === true` 或 `permissions` 包含 `"*"` → 恒为 `true`；
  - 权限码精确匹配，或 `permissions` 中存在以 `":*"` 结尾且前缀匹配的编码。
- 权限上下文加载：页面刷新或登录成功后异步请求 `GET /users/me`；加载期间全局显示加载态（不提前渲染菜单/路由判断）；请求返回 401 由 `apiClient` 统一跳转登录，其他失败给出提示并按无权限降级处理。
- 权限数据在登录后加载一次，放入内存 Context；退出登录时清空。后端仍是权限的最终防线，前端隐藏仅用于体验。
- Mock 模式（`VITE_USE_MOCK=true`）下默认拥有全部权限，不改变现有开发体验。

#### FR-FE-03 菜单、路由与按钮显隐

- 侧边栏菜单项声明所需权限，无权限时不显示：

| 菜单 | 路径 | 所需权限 |
|---|---|---|
| 工作台 | `/` | *（仅登录） |
| Agent管理 | `/agents` | `agent:list` |
| 模型管理 | `/models`（含 `/models/providers`） | `/models` 需 `model:list`；菜单在拥有 `model:list` 或 `provider:list` 任一权限时显示；`/models/providers` 路由需 `provider:list` |
| Prompt管理 | `/prompts` | `prompt:list` |
| 知识库 | `/knowledge` | `knowledge:list` |
| 工具管理 | `/tools` | `tool:list` |
| 对话日志 | `/conversations` | *（仅登录，后端待实现） |
| 数据统计 | `/analytics` | *（仅登录，后端待实现） |
| 系统管理 / 用户管理 | `/system/users` | `user:list` |
| 系统管理 / 角色管理 | `/system/roles` | `role:list` |
| 系统管理 / 权限管理 | `/system/permissions` | `permission:list` |
| 系统管理 / 其余（API密钥、审计日志、告警规则、系统配置） | `/system/*` | *（仅登录，后端待实现） |

- 路由级拦截：无对应权限直接访问路由时展示无权限页（403 页面，提供"返回工作台"按钮），不渲染页面内容。
- 页面内操作按钮（新增/编辑/删除/发布/启停/上传/测试等）根据对应权限码隐藏；表格行内操作按钮同理。若某页面所有操作都无权限，页面仍可作为只读列表展示（前提是有 `*:list` 权限）。
- 一期必须覆盖的页面：系统管理-用户/角色/权限（`/system/users`、`/system/roles`、`/system/permissions`）、Agent 列表/详情/创建、Prompt 列表/创建/版本、模型列表、知识库列表/详情、工具列表/详情。其余页面可先仅做菜单与路由级控制。

#### FR-FE-04 403 提示与无权限页

- 接口返回 403 时给出明确提示（Toast/弹窗："无权限执行该操作"），不跳转登录页。
- 直接访问无权路由时展示 403 页面（新增页面组件，如 `app/src/pages/Forbidden.tsx` 或复用通用组件）。

### 4.4 已实现功能的兼容性要求

- 现有接口路径、请求参数、响应结构（除 `/users/me` 按 FR-AUTH-02 扩展外）保持不变。
- 前端已有的登录、用户/角色/权限管理、业务模块页面功能不受影响；开启鉴权后需使用已登录的 token 访问。
- `init_data.py` 保持幂等，可重复执行；预置管理员 `admin / 123456` 仍可登录并拥有全部权限。
- 现有前端 Mock 模式行为不变。

### 4.5 智能助手（二期规划，本期不实现）

**定位**：平台内嵌的智能助手，面向已登录用户提供自然语言交互入口（例如查询平台数据、辅助创建 Agent/Prompt 等）。具体产品形态与交互细节留待二期启动前单独需求评审，本节仅固定边界与预留约定。

**二期范围（候选，不在本期验收内）**：
- 前端：侧边栏「智能助手」入口与对话页面；入口受权限 `assistant:use` 控制。
- 后端：新增 `assistant` 模块（会话、消息、流式响应等接口），复用现有模型管理、Agent、知识库能力。
- 权限：新增权限点 `assistant:use`，纳入 RBAC 权限清单与角色分配。

**本期只做的预留**：
- 本文档记录权限码命名 `assistant:use`（不落库、不加接口）。
- 不新增数据库表、不新增路由、不改前端菜单。

**二期启动前需要回答的问题**（记录备查）：模型供应商与默认模型选择、是否支持流式输出、会话存储与保留策略、可调用的平台能力范围、权限粒度（仅 `assistant:use` 还是分操作）。

---

## 五、非功能需求

| 类别 | 要求 |
|---|---|
| 兼容性 | 不破坏现有前端页面与接口契约；现有 `.env` 无需新增配置即可启动（JWT 配置项均有默认值） |
| 安全性 | 所有受保护接口服务端强制校验，前端隐藏仅作体验优化；JWT 密钥支持环境变量配置；不在日志中输出明文密码或完整 token（现有 `AuthService` 中的 token 日志输出建议在实现时移除或降级为 debug 且脱敏） |
| 性能 | 权限校验每请求实时查库，不引入缓存；在现有索引与数据量下无额外性能目标 |
| 可维护性 | 权限码集中定义在常量/种子数据中，避免散落魔法字符串；路由覆盖测试防止新增接口漏配权限 |
| 可测试性 | 权限匹配纯函数可单测；鉴权依赖可用 pytest 集成测试验证 |
| 日志 | 鉴权失败（401/403）建议记录结构化日志（用户 ID、接口、所需权限），不含敏感信息 |

---

## 六、技术方案（已评审选定）

### 6.1 方案对比

| 方案 | 做法 | 结论 |
|---|---|---|
| 方案一：接口显式声明权限 | `Depends(require_permission("agent:create"))` 挂在每个路由上，配合路由覆盖测试兜底 | ✅ **已选定**（业务方确认） |
| 方案二：路由装饰器 + 全局默认拒绝 | 装饰器附加权限元数据，全局依赖统一拦截，未声明即拒绝 | 未选：框架层偏重，权限声明不直观 |
| 方案三：中间件按 method + path 匹配 | 独立权限映射表在中间件中校验 | 未选：路径参数匹配脆弱，且与路由定义重复 |

### 6.2 后端改动清单

| 文件 | 改动 |
|---|---|
| `src/core/exceptions.py` | `BizException` 增加 `http_status: int = 200`（保持 `(code, message)` 前两个位置参数兼容现有调用）；`biz_exception_handler` 使用 `exc.http_status` 作为响应的 HTTP 状态码 |
| `src/core/deps.py` | `get_current_user` 统一抛出 `BizException(code=401, message=..., http_status=401)`（含缺少 Authorization 头、格式错误、过期、用户不存在/禁用）；新增 `require_permission(code: str)` 依赖工厂；新增权限匹配辅助函数（或拆分到 `src/core/permissions.py`）；移除 `print(token)` 调试输出 |
| `src/utils/jwt_utils.py` | `oauth2_scheme` 改为 `OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login", auto_error=False)`，避免缺少 Authorization 头时由 FastAPI 返回默认 `{"detail": ...}`；从配置读取密钥与过期时间，不再硬编码；保持 `encode_jwt` / `verify_jwt` 签名不变；移除打印 token/payload 的 `print` |
| `src/core/config.py` + `.env.example` | 新增 `JWT_SECRET_KEY`、`JWT_EXPIRE_MINUTES` 配置项及默认值 |
| `src/modules/user/schema.py` | 新增 `CurrentUserRead`（含 `is_superuser`、`roles`、`permissions`） |
| `src/modules/user/api.py` | `GET /users/me` 改为返回 `CurrentUserRead`，聚合角色权限码（注意现有处理函数与导入的 `get_current_user` 同名，建议改名为 `read_current_user` 避免遮蔽）；其余路由声明权限依赖 |
| `src/modules/{role,permission,provider,model,prompt,knowledge,tool,agent}/api.py` | 按 FR-AZ-06 权限矩阵为每个路由声明 `Depends(require_permission(...))`；知识库上传保留 `current_user` 参数 |
| `src/modules/auth/service.py` | 移除/脱敏 token 日志（现为 `logger.info(f"生成token: {token}")`）；登录逻辑与响应不变 |
| `init_data.py` | `PERM_DEFS` 按 3.3 节全量替换；角色初始权限按 3.4 节；新增**幂等的权限同步逻辑**（见 6.4） |
| `test/` | 新增鉴权测试（见第七章） |

> 数据库表结构无需变更，无需新增 Alembic 迁移（权限/角色数据为种子数据，可能已有环境无权限迁移场景，需按 6.4 兼容处理）。

### 6.3 前端改动清单

| 文件 | 改动 |
|---|---|
| `app/src/services/api/client.ts` | 403 不跳转登录，抛出带状态码的错误（如 `ApiError`）；保持 401 处理 |
| `app/src/services/api/auth.ts` / `mock/auth.ts` / `auth.ts` | 提供 `getCurrentUser()`（Mock 返回全权限用户）；前端已有 `apiSystemService.getCurrentUser()` 调用 `/users/me`（`app/src/services/api/system.ts`），实现时以 `authService.getCurrentUser()` 为准并让原方法复用或移除，避免两处重复维护 |
| `app/src/contexts/AuthContext.tsx`（新增） | 登录后加载当前用户与权限、提供 `hasPermission`、`logout` 清除状态 |
| `app/src/components/PermissionGuard.tsx` 或路由守卫（新增） | 路由级权限拦截，无权限渲染 403 页 |
| `app/src/pages/Forbidden.tsx`（新增） | 403 无权限页面 |
| `app/src/layouts/DashboardLayout.tsx` | 菜单项配置 `permission`，按权限过滤显示 |
| `app/src/pages/system/{Users,Roles,Permissions}.tsx`、`agent/*`、`prompt/*`、`model/*`、`knowledge/*`、`tool/*` | 操作按钮按权限码显隐（按 FR-FE-03 一期覆盖范围） |
| `app/src/App.tsx` | 受保护路由包裹权限校验（登录守卫之外） |

### 6.4 数据初始化与升级

- `init_data.py` 的 `seed_auth` 在空库时按新的 `PERM_DEFS` / 角色权限创建数据。
- 针对**已经初始化过的数据库**（`users` 表非空，现有 `seed_auth` 会直接 return）：
  - 在 `init_data.py` 中新增 `sync_permissions()`：按 `code` 幂等地补建缺失的权限点；将新权限同步授予 `admin` 角色；`operator` 角色补齐 3.4 节所列只读权限（不回收已手动调整的其他权限，或按实现约定只增不减）；确保 `admin` 用户 `is_superuser = true`。
  - 权限码迁移映射：旧 `role:assign` 与新 `role:assign_permission` 语义一致（仅改名），持有旧码的角色改授 `role:assign_permission`；旧 `user:update` 无对应接口，直接丢弃，不迁移。
  - 旧的模块通配编码（`agent:*`、`model:*`、`prompt:*`、`knowledge:*`、`tool:*`）删除时不直接保留：`admin` 角色授予 3.3 节全部新权限点；`operator` 角色按 3.4 节补齐只读权限（只增不减）；其他已有角色若原先持有某模块通配编码，则改为授予该模块的 `*:list` 只读权限（例如 `agent:list`），**不自动授予写权限**，避免权限被放大；如需写权限由管理员在页面手动分配。
  - 其他角色已有的自定义权限保持不变（除上述被删除/改名的旧码外）。
  - 实现后需在现有本地数据库（`chenguang.db`）执行一次 `init_data.py` 验证幂等升级。

### 6.5 测试方案

**后端（pytest，位于 `test/`）**：
1. 权限匹配函数单测：精确匹配、`资源:*` 前缀匹配、子资源 `knowledge:document:*`、全局 `*`、不匹配返回 false。
2. `require_permission` 依赖测试：
   - 无 token / 非法 token / 过期 token → HTTP 401；
   - 已登录但无权限 → HTTP 403（HTTP 状态码与 body `code` 均为 403）；
   - 有精确权限 → 放行（200）；
   - 有通配权限 → 放行；
   - `is_superuser` 无角色 → 放行；
   - 禁用用户 → 401。
3. 路由覆盖测试：遍历 `app.routes`，除公开白名单外所有 `/api/v1` 路由都带有登录/权限依赖（通过检查依赖调用链中的标记实现）。
4. `GET /users/me` 测试：返回 `roles`、`permissions`、`is_superuser`；超管返回 `["*"]`。
5. 权限变更实时生效测试：移除角色权限后，同一 token 再次调用受保护接口返回 403。
6. 权限错误响应语义测试：业务异常仍为 HTTP 200；401/403 为对应 HTTP 状态码。
7. 既有测试基线：`test/test_jwt.py::test_my_token` 使用硬编码 token（已于 2026-03-17 过期），当前已失败。实现时一并修正（改为动态生成有效 token，或删除该过期用例），保证 `pytest` 全量通过。

**前端验证**：
- `npm run lint`、`npm run build` 通过。
- 手动验证：admin 可见全部菜单/按钮；只读角色只能看到有权限的菜单且操作按钮隐藏；无权限路由显示 403 页面；接口 403 时提示无权限且不退出登录；token 失效后任意请求跳转登录页。

---

## 七、验收标准

| 编号 | 验收场景 | 预期结果 |
|---|---|---|
| AC-01 | 未登录直接调用 `GET /api/v1/agents` | HTTP 401，body `code=401`；前端跳转 `/login` |
| AC-02 | 使用过期或伪造 token 调用任意受保护接口 | HTTP 401，body `code=401` |
| AC-03 | 普通用户无 `agent:create` 权限调用 `POST /api/v1/agents` | HTTP 403，body `code=403`，提示无权限 |
| AC-04 | 普通用户拥有 `agent:*` 权限调用 `POST /api/v1/agents` | 正常返回 200，业务成功 |
| AC-05 | 超级管理员不分配任何角色调用任意受保护接口 | 正常返回 200 |
| AC-06 | `GET /api/v1/users/me` | 返回 `is_superuser`、`roles`、`permissions`（超管为 `["*"]`） |
| AC-07 | 管理员移除某角色权限后，该角色用户持原 token 再请求对应接口 | 立即返回 403，无需重新登录 |
| AC-08 | 业务失败（如验证码错误）调用登录接口 | 仍为 HTTP 200 + 业务错误码，前端正常提示 |
| AC-09 | 前端以只读角色登录（由 admin 在用户管理页新建用户并分配 `operator` 角色后登录，种子数据不额外预置演示账号） | 无权限的菜单不显示；直接访问无权路由显示 403 页；页面无权限按钮隐藏 |
| AC-10 | 自动化路由覆盖测试 | 除公开白名单外无未受保护的 `/api/v1` 接口，测试通过 |
| AC-11 | 全量后端测试 + 前端 lint/build | 全部通过 |
| AC-12 | 智能助手 | 本期无代码、无路由、无表结构变更；仅 PRD 中有规划与预留记录 |

---

## 八、风险、约束与遗留事项

| 项 | 说明 |
|---|---|
| 开启全接口鉴权的影响面 | 已排查绕过 `apiClient` 的直接 `fetch`：除 `services/api/auth.ts`（验证码/登录均为公开接口）外，仅 `app/src/pages/model/Test.tsx:96` 直连 `POST http://localhost:8080/api/v1/chat/stream`；该后端路由并不存在，且它读取 `localStorage['token']`（实际键为 `access_token`），属于已失效代码。本期不要求修复该页面，但不得因此改动鉴权策略 |
| 403 与 401 状态码变更 | 这是对现有 `BizException` 行为的扩展，需确保现有依赖 `HTTP 200` 的业务错误不受影响（仅鉴权异常指定 `http_status`） |
| 权限升级规则 | 6.4 节旧角色权限按"只增不减 + 旧模块通配降级为对应 `list` 只读权限"迁移，业务方评审时可确认该规则 |
| 智能助手需求未细化 | 二期启动前需单独评审，本文档仅作边界与命名预留 |
| 尚无后端实现的模块 | 对话日志、数据统计、系统管理其余菜单在前端仅有 Mock 页面，本期不做权限控制，菜单对登录用户保持可见 |

---

## 九、评审记录

| 轮次 | 评审人 | 日期 | 结论 | 说明 |
|---|---|---|---|---|
| 需求对齐 | 业务方 + 编写者 | 2026-12-17 | 已确认 | 授权粒度选 A（接口级功能权限）；实现选方案一（显式声明依赖） |
| 自审（编写者） | 编写者 | 2026-12-17 | 通过 | 见 `docs/prd/PROJECT_SPEC_V2_REVIEW.md` |
| 业务方评审 | 待定 | — | 待评审 | 评审通过后提交并推送至 Gitee |

---

## 十、变更记录

| 版本 | 日期 | 变更内容 |
|---|---|---|
| V2.0 | 2026-12-17 | 新增 RBAC 认证（登录）与授权（接口级权限校验）需求；新增智能助手二期规划；补充权限点清单、接口权限矩阵、前后端改造范围、验收标准 |
