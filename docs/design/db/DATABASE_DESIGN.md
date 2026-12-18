# 辰光 Agent 平台 · 数据库设计报告

| 项 | 内容 |
|---|---|
| 文档编号 | CG-DB-000 |
| 文档版本 | V1.0 |
| 编写日期 | 2026-12-18 |
| 依据文档 | `docs/prd/PROJECT_SPEC_V3.md`（CG-PRD-003 V3.0）、`docs/design/plans/rbac-plan.md`（CG-PLAN-012）、`src/modules/*/model.py` |
| 目标数据库 | 关系型：MySQL 8.0+（开发阶段 SQLite）；NoSQL：Redis |
| 文档状态 | 待评审 |
| 配套产物 | `script.sql`、`init_data.sql`、`er-conceptual.png`、`er-physical.png`、`er-conceptual.html`、`er-physical.html` |

> 本文档描述辰光 Agent 平台数据库的概念模型、逻辑模型、物理模型、Redis 键空间设计、初始化数据与落地约定。
> 物理表结构以当前 ORM（`src/modules/*/model.py`）与 PRD V3 第 5 章为基线；RBAC 权限点与角色权限以 PRD V3 第 3.4、3.5 节为基线。

---

## 一、设计目标与原则

### 1.1 设计目标

1. **一套模型、两种引擎**：开发阶段使用 SQLite 免依赖启动，生产环境切换 MySQL 8.0+，ORM 层屏蔽两者差异。
2. **RBAC 数据可执行**：用户、角色、权限与两张关联表承载“用户—角色—权限”的实时授权判定，支持接口级权限校验与超级管理员放行。
3. **业务域完整覆盖**：Agent、模型供应商、模型、Prompt、知识库（文档/分段）、工具六类业务数据均有独立表与版本快照。
4. **可审计、可回溯**：Prompt 与 Agent 采用版本快照表（`prompt_versions`、`agent_versions`）记录发布/回滚；关键表保留 `created_at`、`updated_at`。
5. **初始化可重复**：种子数据使用幂等脚本落库（`INSERT IGNORE`），与 `init_data.py` 的幂等初始化语义一致。

### 1.2 设计原则

- **主键统一**：所有主表继承 `BaseModel`，使用 `id` 自增主键（MySQL `BIGINT`；SQLite 下为 `INTEGER` 变体），并带 `created_at`、`updated_at`。
- **关联表防重**：多对多关系使用复合主键关联表（`user_roles`、`role_permissions`），天然防止重复关联。
- **外键行为明确**：删除父记录时，从属数据按业务语义级联删除（`CASCADE`），模型被删除时 Agent 的 `model_id` 置空（`SET NULL`）。
- **JSON 只存柔性配置**：Agent/Prompt/工具的配置、变量、能力标签等使用 `JSON` 列保存，不做频繁筛选的字段不建索引。
- **敏感数据最小化**：`users.hashed_password` 只存 bcrypt 哈希；`model_providers.api_key` 在应用中应加密存储，日志中不输出明文。
- **权限实时求值**：权限判定不缓存、不写入 JWT，每次请求实时读取 `users → roles → permissions`（PRD V3 §3.7 / FR-AZ-04）。
- **命名规范**：表名、列名统一 `snake_case`；表名使用复数（`users`、`roles`）；唯一约束以 `uk_`、普通索引以 `idx_`、外键约束以 `fk_` 为前缀。

### 1.3 设计范围

| 范围 | 内容 |
|---|---|
| **纳入** | 15 张关系表（13 张主表 + 2 张关联表）的 DDL、索引、外键、注释；MySQL 初始化脚本；Redis 键空间说明；概念/物理 ER 图；SQLite 开发差异说明 |
| **不纳入** | 对话日志、数据统计、API Key、审计日志、告警规则、系统配置等尚无后端实现的模块（PRD V3 §2.6 明确本期不做）；智能助手二期表结构（仅预留权限码 `assistant:use`，不落表） |
| **说明** | `alembic_version` 为 Alembic 迁移元数据表，不属于业务表，不计入 15 张表 |

---

## 二、数据库选型与部署架构

### 2.1 选型结论

| 类别 | 选型 | 阶段 | 用途 |
|---|---|---|---|
| 关系型数据库 | **MySQL 8.0+** | 生产环境 | 用户、角色、权限、供应商、模型、Prompt、知识库、工具、Agent 及版本快照等全部业务数据 |
| 关系型数据库（开发简化） | **SQLite**（`sqlite+aiosqlite:///./chenguang.db`） | 本地开发阶段 | 免 Docker 启动，建表与数据与 MySQL 目标结构一致 |
| NoSQL 数据库 | **Redis** | 生产环境（开发用 fakeredis） | 图形验证码存储与短时过期控制；当前不用于业务数据持久化 |
| 对象存储（非数据库） | MinIO | 可选部署 | 知识库原始文档（`documents.minio_path` 指向）——不属于本文数据库模型范围 |

### 2.2 部署与连接关系

```
┌─────────────────────────────┐
│  FastAPI 后端 (src/)         │
│  SQLAlchemy 2.0 async        │
│  redis.asyncio 客户端         │
└──────────────┬──────────────┘
               │
      ┌────────┴─────────┐
      ▼                  ▼
┌───────────────┐   ┌──────────────┐
│ MySQL 8.0+    │   │ Redis        │
│ chenguang     │   │ captcha:*    │
│ 15 张业务表   │   │ TTL 300s     │
└───────────────┘   └──────────────┘
       ▲
       │ 开发阶段替换为 SQLite 文件 ./chenguang.db + fakeredis（内存）
```

### 2.3 环境差异

| 项 | 开发（SQLite） | 生产（MySQL） |
|---|---|---|
| 连接串 | `sqlite+aiosqlite:///./chenguang.db` | `mysql+asyncmy://<user>:<password>@<host>:3306/chenguang` |
| 建表方式 | `Base.metadata.create_all` / `alembic upgrade head` / `init_data.py` | 执行 `script.sql`（或 Alembic 迁移） |
| 自增主键 | `INTEGER PRIMARY KEY` | `BIGINT AUTO_INCREMENT` |
| 字符集 | 默认 UTF-8 | `utf8mb4` / `utf8mb4_unicode_ci` |
| 缓存 | `fakeredis`（内存） | Redis |
| 数据库命名 | 文件 `chenguang.db` | 库名 `chenguang` |

---

## 三、概念设计模型

### 3.1 实体清单（13 个主实体）

| 编号 | 实体 | 中文名 | 所属域 | 说明 |
|---|---|---|---|---|
| E-01 | `users` | 用户 | RBAC | 平台登录主体，支持启用/禁用与超级管理员标记 |
| E-02 | `roles` | 角色 | RBAC | 权限集合，如 `admin`、`operator` |
| E-03 | `permissions` | 权限点 | RBAC | `资源:动作` 编码，全局唯一 |
| E-04 | `model_providers` | 模型供应商 | 模型 | 供应商连接信息与 API 密钥 |
| E-05 | `models` | 大语言模型 | 模型 | 模型标识、能力、上下文、价格、状态 |
| E-06 | `prompts` | Prompt 模板 | Prompt | 提示词正文、变量、当前版本与状态 |
| E-07 | `prompt_versions` | Prompt 版本 | Prompt | Prompt 发布/回滚的不可变内容快照 |
| E-08 | `knowledge_bases` | 知识库 | 知识库 | 分段策略、检索策略与统计信息 |
| E-09 | `documents` | 知识库文档 | 知识库 | 上传文件元数据、处理状态与 MinIO 路径 |
| E-10 | `segments` | 文档分段 | 知识库 | 文档切分后的内容片段与命中统计 |
| E-11 | `tools` | 工具 | 工具 | Function Calling 工具定义、配置与调用统计 |
| E-12 | `agents` | Agent | Agent | Agent 配置、关联模型、运行状态与当前版本 |
| E-13 | `agent_versions` | Agent 版本 | Agent | Agent 发布/回滚的配置快照 |

**关联实体（物理层）**：`user_roles`（用户—角色，M:N）、`role_permissions`（角色—权限，M:N）。概念层以 M:N 关系表达，物理层落地为复合主键关联表。

### 3.2 业务规则

| 编号 | 规则 |
|---|---|
| C-01 | 一个用户可拥有多个角色；一个角色可包含多个权限点（均为 M:N） |
| C-02 | 用户的权限集合 = 其所有角色包含的权限点的**并集** |
| C-03 | `users.is_superuser = true` 的用户视为拥有 `*`（全部权限），与其角色无关 |
| C-04 | `users.username`、`users.email` 全局唯一；`roles.code`、`permissions.code` 全局唯一 |
| C-05 | 权限判定实时求值，不缓存、不写入 JWT（PRD V3 §3.7） |
| C-06 | 一个供应商可拥有多个模型；删除供应商时其模型级联删除（`models.provider_id` CASCADE） |
| C-07 | 一个模型可被多个 Agent 引用；删除模型时 Agent 的 `model_id` 置空（SET NULL） |
| C-08 | 一个 Prompt 拥有多个版本快照，同一时刻至多一个 `is_current = true`（应用层保证） |
| C-09 | 一个知识库拥有多个文档与分段；删除知识库时其文档、分段级联删除 |
| C-10 | 一个文档拥有多个分段；分段同时冗余 `knowledge_base_id` 便于按知识库检索，删除文档时分段级联删除 |
| C-11 | 一个 Agent 拥有多个版本快照，`agents.version` 与当前 `agent_versions.version` 对应（应用层保证） |
| C-12 | `tools.name` 全局唯一；`models.model_id` 全局唯一 |

### 3.3 实体关系图（概念模型）

> 高清 PNG：`docs/design/db/er-conceptual.png`（5220 × 3165 px，SVG 内容按 3x 光栅化，含标题且四周留白对称）；源文件 `er-conceptual.html`。

<p align="center">
  <img src="./er-conceptual.png" alt="辰光 Agent 平台概念数据模型 ER Diagram" width="100%" />
</p>

### 3.4 关系汇总

| 关系 | 基数 | 实现 | 删除行为 |
|---|---|---|---|
| 用户 — 角色 | M:N | `user_roles(user_id, role_id)` | CASCADE |
| 角色 — 权限 | M:N | `role_permissions(role_id, permission_id)` | CASCADE |
| 供应商 — 模型 | 1:N | `models.provider_id` | CASCADE |
| 模型 — Agent | 1:N（可空） | `agents.model_id` | SET NULL |
| Prompt — Prompt 版本 | 1:N | `prompt_versions.prompt_id` | CASCADE |
| 知识库 — 文档 | 1:N | `documents.knowledge_base_id` | CASCADE |
| 文档 — 分段 | 1:N | `segments.document_id` | CASCADE |
| 知识库 — 分段 | 1:N | `segments.knowledge_base_id`（冗余外键，便于按知识库检索；概念图通过文档间接表达，见物理模型） | CASCADE |
| Agent — Agent 版本 | 1:N | `agent_versions.agent_id` | CASCADE |

---

## 四、逻辑设计模型

### 4.1 分域结构

| 域 | 表 | 说明 |
|---|---|---|
| RBAC 权限域 | `users`、`roles`、`permissions`、`user_roles`、`role_permissions` | 认证与授权的基础数据；权限判定固定 3 条 selectin 查询 |
| 模型域 | `model_providers`、`models` | 供应商连接与模型定价/能力 |
| Prompt 域 | `prompts`、`prompt_versions` | Prompt 主体与发布版本快照 |
| 知识库域 | `knowledge_bases`、`documents`、`segments` | RAG 文档处理链路 |
| 工具域 | `tools` | 工具注册、配置、Function Calling 定义与统计 |
| Agent 域 | `agents`、`agent_versions` | Agent 主体、版本快照与发布 |

### 4.2 数据量级与增长预估（当前规划）

| 表 | 增长特征 | 备注 |
|---|---|---|
| `users` / `roles` / `permissions` | 低频增长 | 权限点目标 49 条（`init_data.sql`）；当前库仍为旧 12 项，见 §7.1 |
| `model_providers` / `models` | 低频增长 | 属于配置型数据 |
| `prompts` / `prompt_versions` | 中频增长 | 每次发布新增版本快照 |
| `knowledge_bases` / `documents` / `segments` | `segments` 增长最快 | 单文档可切分出数百至数千分段；`segments.content` 为 TEXT |
| `tools` | 低频增长 | 当前 4 条演示数据 |
| `agents` / `agent_versions` | 中频增长 | 每次发布新增版本快照 |

### 4.3 版本管理设计

- **Prompt 版本**：`prompt_versions` 保存 `content` 内容快照与 `changelog`；`is_current` 标记当前版本；`prompt.version` 冗余当前版本号便于列表展示。
- **Agent 版本**：`agent_versions` 保存 `config` 完整配置快照；`agents.version` 冗余当前版本号；回滚即将目标快照的 `is_current` 置为 true 并同步 `agents.version`。
- 说明：`is_current` 的唯一性目前由应用服务层保证，数据库层不建唯一索引（若需要强约束，可后续引入 `(prompt_id, is_current)` 的部分唯一索引方案，MySQL 不支持部分索引，需要应用层保证）。

---

## 五、物理设计模型

### 5.1 MySQL 物理模型约定

| 项 | 约定 |
|---|---|
| 引擎 | InnoDB |
| 字符集 / 排序规则 | `utf8mb4` / `utf8mb4_unicode_ci` |
| 主键 | `BIGINT NOT NULL AUTO_INCREMENT` |
| 布尔类型 | `TINYINT(1)`，1=true / 0=false |
| 时间类型 | `DATETIME`；`created_at` 默认 `CURRENT_TIMESTAMP`；`updated_at` 默认 `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` |
| 金额 / 比率 | `DECIMAL(10,6)`（价格）、`DECIMAL(5,2)`（成功率百分比） |
| 配置类字段 | `JSON` |
| 外键约束 | 显式命名 `fk_<表>_<列>`，删除行为按业务语义设置 |

### 5.2 SQLAlchemy → MySQL / SQLite 类型映射

| ORM / Python 类型 | MySQL | SQLite | 说明 |
|---|---|---|---|
| `BigInteger`（主键） | `BIGINT` | `INTEGER`（`with_variant`） | SQLite 仅 `INTEGER PRIMARY KEY` 支持自增 |
| `BigInteger`（外键） | `BIGINT` | `INTEGER` | 与主键类型一致 |
| `String(n)` | `VARCHAR(n)` | `VARCHAR(n)` | 迁移时按业务长度确认 |
| `Text` | `TEXT` | `TEXT` | 长文本 |
| `Integer` | `INT` | `INTEGER` | 计数、长度、序号 |
| `Float` | `FLOAT` | `REAL` | `similarity_threshold` |
| `Numeric(5,2)` / `Numeric(10,6)` | `DECIMAL(5,2)` / `DECIMAL(10,6)` | `NUMERIC` | 成功率、价格 |
| `Boolean` | `TINYINT(1)` | `BOOLEAN` | 状态标记 |
| `JSON` | `JSON` | `JSON`（文本） | 配置与变量 |
| `DateTime` | `DATETIME` | `DATETIME` | 时间戳 |

### 5.3 物理模型 ER 图

> 高清 PNG：`docs/design/db/er-physical.png`（7980 × 6063 px，SVG 内容按 3x 光栅化，含标题且四周留白对称）；源文件 `er-physical.html`。
> 图中展示 15 张 MySQL 表的字段、类型、主键/外键标记、唯一约束、`ON DELETE` 行为，以及左下角 Redis 键空间说明。

<p align="center">
  <img src="./er-physical.png" alt="辰光 Agent 平台物理数据模型 ER Diagram（MySQL + Redis）" width="100%" />
</p>

### 5.4 表清单与索引/外键汇总

| 表名 | 主键 | 唯一约束 / 索引 | 外键（ON DELETE） |
|---|---|---|---|
| `users` | `id` | `uk_users_username(username)`、`uk_users_email(email)` | — |
| `roles` | `id` | `uk_roles_code(code)` | — |
| `permissions` | `id` | `uk_permissions_code(code)` | — |
| `user_roles` | `(user_id, role_id)` | `idx_user_roles_role_id(role_id)` | `user_id → users.id` CASCADE；`role_id → roles.id` CASCADE |
| `role_permissions` | `(role_id, permission_id)` | `idx_role_permissions_permission_id(permission_id)` | `role_id → roles.id` CASCADE；`permission_id → permissions.id` CASCADE |
| `model_providers` | `id` | — | — |
| `models` | `id` | `uk_models_model_id(model_id)`、`idx_models_provider_id(provider_id)` | `provider_id → model_providers.id` CASCADE |
| `prompts` | `id` | — | — |
| `prompt_versions` | `id` | `idx_prompt_versions_prompt_id(prompt_id)` | `prompt_id → prompts.id` CASCADE |
| `knowledge_bases` | `id` | — | — |
| `documents` | `id` | `idx_documents_knowledge_base_id(knowledge_base_id)` | `knowledge_base_id → knowledge_bases.id` CASCADE |
| `segments` | `id` | `idx_segments_knowledge_base_id(knowledge_base_id)`、`idx_segments_document_id(document_id)` | `knowledge_base_id → knowledge_bases.id` CASCADE；`document_id → documents.id` CASCADE |
| `tools` | `id` | `uk_tools_name(name)` | — |
| `agents` | `id` | `idx_agents_model_id(model_id)` | `model_id → models.id` SET NULL |
| `agent_versions` | `id` | `idx_agent_versions_agent_id(agent_id)` | `agent_id → agents.id` CASCADE |

> 索引命名：ORM 侧为 `ix_users_*` 唯一索引或匿名 UNIQUE 约束，`script.sql` 统一命名为 `uk_*`，语义一致，便于 MySQL 侧可读。

### 5.5 数据字典

以下逐表列出字段、类型、空值、默认值与说明。MySQL DDL 见 `script.sql`。

#### 5.5.1 `users`（用户表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `username` | VARCHAR(50) | 否 | — | 唯一；用户名 |
| `email` | VARCHAR(100) | 否 | — | 唯一；邮箱 |
| `hashed_password` | VARCHAR(255) | 否 | — | bcrypt 哈希 |
| `is_active` | TINYINT(1) | 否 | 1 | 是否启用 |
| `is_superuser` | TINYINT(1) | 否 | 0 | 超级管理员 |
| `last_login` | DATETIME | 是 | NULL | 最后登录时间 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP ON UPDATE | 更新时间 |

#### 5.5.2 `roles`（角色表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `code` | VARCHAR(100) | 否 | — | 唯一；角色编码 |
| `name` | VARCHAR(100) | 否 | — | 角色名称 |
| `description` | VARCHAR(200) | 是 | NULL | 角色描述 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.3 `permissions`（权限点表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `code` | VARCHAR(100) | 否 | — | 唯一；权限编码，如 `agent:create`、`knowledge:document:upload` |
| `name` | VARCHAR(100) | 否 | — | 权限名称 |
| `description` | VARCHAR(200) | 是 | NULL | 权限描述 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.4 `user_roles`（用户-角色关联表）

| 字段 | 类型 | 空 | 约束/说明 |
|---|---|---|---|
| `user_id` | BIGINT | 否 | 主键；`→ users.id` ON DELETE CASCADE |
| `role_id` | BIGINT | 否 | 主键；`→ roles.id` ON DELETE CASCADE |

#### 5.5.5 `role_permissions`（角色-权限关联表）

| 字段 | 类型 | 空 | 约束/说明 |
|---|---|---|---|
| `role_id` | BIGINT | 否 | 主键；`→ roles.id` ON DELETE CASCADE |
| `permission_id` | BIGINT | 否 | 主键；`→ permissions.id` ON DELETE CASCADE |

#### 5.5.6 `model_providers`（模型供应商表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(100) | 否 | — | 供应商名称 |
| `type` | VARCHAR(50) | 否 | — | `openai` / `anthropic` / `aliyun` / `azure` / `local` / `custom` |
| `status` | VARCHAR(50) | 否 | `disconnected` | `connected` / `disconnected` / `error` |
| `endpoint` | VARCHAR(500) | 否 | — | API 端点地址 |
| `api_key` | TEXT | 是 | NULL | API 密钥（应用层加密存储） |
| `description` | VARCHAR(500) | 是 | NULL | 描述 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.7 `models`（大语言模型表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(100) | 否 | — | 模型显示名称 |
| `model_id` | VARCHAR(100) | 否 | — | 唯一；模型标识符，如 `gpt-4o` |
| `provider_id` | BIGINT | 否 | — | `→ model_providers.id` CASCADE |
| `capabilities` | VARCHAR(500) | 是 | NULL | 能力标签，逗号分隔 |
| `context_length` | INT | 否 | 4096 | 上下文窗口 |
| `status` | VARCHAR(50) | 否 | `available` | `available` / `unavailable` / `rate_limited` |
| `input_price` | DECIMAL(10,6) | 否 | 0 | 输入价格（每 1K tokens） |
| `output_price` | DECIMAL(10,6) | 否 | 0 | 输出价格（每 1K tokens） |
| `currency` | VARCHAR(10) | 否 | `USD` | 货币单位 |
| `is_default` | TINYINT(1) | 否 | 0 | 是否默认模型 |
| `description` | TEXT | 是 | NULL | 模型描述 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.8 `prompts`（Prompt 模板表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(200) | 否 | — | 名称 |
| `description` | VARCHAR(500) | 是 | NULL | 描述 |
| `category` | VARCHAR(50) | 否 | `general` | 分类 |
| `tags` | JSON | 是 | NULL | 标签，JSON 数组 |
| `content` | TEXT | 否 | — | Prompt 正文 |
| `variables` | JSON | 是 | NULL | 变量定义，JSON 数组 |
| `version` | VARCHAR(50) | 否 | `v0.1` | 当前版本号 |
| `status` | VARCHAR(50) | 否 | `draft` | `draft` / `published` |
| `created_by` | VARCHAR(100) | 是 | NULL | 创建者（用户名） |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.9 `prompt_versions`（Prompt 版本表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `prompt_id` | BIGINT | 否 | — | `→ prompts.id` CASCADE |
| `version` | VARCHAR(50) | 否 | — | 版本号 |
| `content` | TEXT | 否 | — | 该版本内容快照 |
| `changelog` | VARCHAR(500) | 是 | NULL | 变更说明 |
| `is_current` | TINYINT(1) | 否 | 0 | 是否当前版本 |
| `published_by` | VARCHAR(100) | 是 | NULL | 发布者 |
| `published_at` | DATETIME | 是 | NULL | 发布时间 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.10 `knowledge_bases`（知识库表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(200) | 否 | — | 名称 |
| `description` | VARCHAR(500) | 是 | NULL | 描述 |
| `status` | VARCHAR(50) | 否 | `empty` | `ready` / `indexing` / `error` / `empty` |
| `document_count` | INT | 否 | 0 | 文档数量 |
| `segment_count` | INT | 否 | 0 | 分段数量 |
| `embedding_model` | VARCHAR(100) | 否 | `text-embedding-ada-002` | 向量化模型 |
| `chunk_method` | VARCHAR(20) | 否 | `fixed` | `fixed` / `sentence` / `paragraph` |
| `chunk_size` | INT | 否 | 500 | 分段大小（tokens） |
| `chunk_overlap` | INT | 否 | 50 | 重叠大小（tokens） |
| `retrieval_strategy` | VARCHAR(20) | 否 | `hybrid` | `vector` / `fulltext` / `hybrid` |
| `top_k` | INT | 否 | 5 | 返回结果数 |
| `similarity_threshold` | FLOAT | 否 | 0.7 | 相似度阈值 |
| `created_by` | VARCHAR(100) | 是 | NULL | 创建者 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.11 `documents`（知识库文档表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `knowledge_base_id` | BIGINT | 否 | — | `→ knowledge_bases.id` CASCADE |
| `file_name` | VARCHAR(500) | 否 | — | 文件名 |
| `file_type` | VARCHAR(50) | 否 | — | `pdf` / `docx` / `md` / `txt` / `html` / `csv` |
| `file_size` | VARCHAR(50) | 是 | NULL | 文件大小展示值 |
| `minio_path` | VARCHAR(1000) | 是 | NULL | MinIO 对象路径 |
| `status` | VARCHAR(50) | 否 | `pending` | `pending` / `processing` / `completed` / `failed` |
| `segment_count` | INT | 否 | 0 | 分段数量 |
| `word_count` | INT | 否 | 0 | 字数 |
| `error_message` | TEXT | 是 | NULL | 错误信息 |
| `uploaded_by` | VARCHAR(100) | 是 | NULL | 上传者 |
| `processed_at` | DATETIME | 是 | NULL | 处理完成时间 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.12 `segments`（文档分段表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `knowledge_base_id` | BIGINT | 否 | — | `→ knowledge_bases.id` CASCADE |
| `document_id` | BIGINT | 否 | — | `→ documents.id` CASCADE |
| `position` | INT | 否 | — | 文档内位置序号 |
| `content` | TEXT | 否 | — | 分段内容 |
| `word_count` | INT | 否 | 0 | 字数 |
| `token_count` | INT | 否 | 0 | Token 数 |
| `hit_count` | INT | 否 | 0 | 检索命中次数 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.13 `tools`（工具表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(200) | 否 | — | 唯一；工具名称 |
| `description` | TEXT | 是 | NULL | 描述 |
| `type` | VARCHAR(50) | 否 | — | `builtin` / `http_api` / `custom_function` |
| `status` | VARCHAR(50) | 否 | `disabled` | `enabled` / `disabled` / `error` |
| `config` | JSON | 是 | NULL | 工具配置 |
| `function_definition` | JSON | 是 | NULL | Function Calling 定义（OpenAI 格式） |
| `call_count_7d` | INT | 否 | 0 | 近 7 天调用次数 |
| `success_rate` | DECIMAL(5,2) | 否 | 0 | 成功率 % |
| `avg_latency` | INT | 否 | 0 | 平均延迟 ms |
| `created_by` | VARCHAR(100) | 是 | NULL | 创建者 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.14 `agents`（Agent 表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `name` | VARCHAR(200) | 否 | — | 名称 |
| `description` | TEXT | 是 | NULL | 描述 |
| `type` | VARCHAR(50) | 否 | — | `conversation` / `tool` / `analysis` / `creative` / `workflow` |
| `status` | VARCHAR(50) | 否 | `draft` | `active` / `inactive` / `error` / `draft` |
| `model_id` | BIGINT | 是 | NULL | `→ models.id` SET NULL |
| `config` | JSON | 是 | NULL | Agent 完整配置 |
| `success_rate` | DECIMAL(5,2) | 否 | 0 | 成功率 % |
| `call_count_7d` | INT | 否 | 0 | 近 7 天调用次数 |
| `version` | VARCHAR(50) | 否 | `v0.1` | 当前版本号 |
| `created_by` | VARCHAR(100) | 是 | NULL | 创建者 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

#### 5.5.15 `agent_versions`（Agent 版本表）

| 字段 | 类型 | 空 | 默认 | 约束/说明 |
|---|---|---|---|---|
| `id` | BIGINT | 否 | 自增 | 主键 |
| `agent_id` | BIGINT | 否 | — | `→ agents.id` CASCADE |
| `version` | VARCHAR(50) | 否 | — | 版本号 |
| `config` | JSON | 是 | NULL | 配置快照 |
| `changelog` | VARCHAR(500) | 是 | NULL | 变更说明 |
| `is_current` | TINYINT(1) | 否 | 0 | 是否当前版本 |
| `published_by` | VARCHAR(100) | 是 | NULL | 发布者 |
| `published_at` | DATETIME | 是 | NULL | 发布时间 |
| `created_at` / `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 时间戳 |

---

## 六、Redis（NoSQL）设计

### 6.1 定位与边界

Redis 在本平台中仅用于**短生命周期、可丢失、可重建**的临时数据。当前已实现的键空间只有图形验证码：

- 验证码生成 → 写入 Redis，5 分钟过期；
- 登录校验 → 读取并比对验证码，**校验成功后立即删除**；
- 验证码校验失败（不存在/错误）不会自动续期，依赖 TTL 回收。

明确不放入 Redis 的数据：

| 数据 | 原因 |
|---|---|
| 登录会话 / token 黑名单 | JWT 为无状态令牌，本期不做服务端登出黑名单（PRD V3 §2.6 非目标） |
| 用户权限列表 / RBAC 权限码 | 权限变更需实时生效，每次请求实时读库，不缓存（PRD V3 §3.7 / FR-AZ-04） |
| Prompt、知识库等业务数据 | 属于持久化业务数据，由 MySQL 存储；分段向量索引后续按 RAG 方案另行设计 |
| 频控 / 限流键（尚未实现） | 当前无接口级限流实现；若后续引入再补充键设计 |

### 6.2 键命名规范

| 项 | 约定 |
|---|---|
| 分隔符 | 冒号 `:` |
| 前缀 | 业务域小写英文，如 `captcha:` |
| 动态段 | 使用业务 ID / UUID，如 `captcha:{uuid}` |
| 过期 | 必须设置 TTL，禁止永久键 |
| 键名长度 | 控制在 128 字节以内（当前 `captcha:` + UUID 共 44 字符） |

### 6.3 键空间明细

| 键模式 | 类型 | 值 | TTL | 写入 | 读取 / 删除 | 说明 |
|---|---|---|---|---|---|---|
| `captcha:{uuid}` | String | 4 位验证码（大写字母 + 数字，去除易混淆字符 `0/1/5`） | 300 秒（接口返回时剩余 TTL 不可见） | `GET /api/v1/captcha` 生成 `uuid` 并 `SET key value EX 300` | `POST /api/v1/captcha` 或登录校验时 `GET` + 比对成功后 `DEL` | 验证码接口响应返回 `key`（UUID）与 base64 图片；前端提交 `captcha_key`/`captcha_code` |

### 6.4 读写流程

```
GET /api/v1/captcha
   │ 随机 4 位 code + UUID
   │ SET captcha:{uuid} = code EX 300
   ▼
返回 { key: uuid, image: data:image/png;base64,... }

POST /api/v1/auth/login
   │ GET captcha:{uuid}
   │ 不存在 → 业务异常 10001「验证码不存在或已过期」
   │ 不一致 → 业务异常 10002「验证码错误」
   │ 一致   → DEL captcha:{uuid}
   ▼
校验用户名/密码（bcrypt）→ 更新 last_login → 签发 JWT
```

### 6.5 运行环境与运维

- **开发环境**：`src/infra/redis_cache.py` 使用 `fakeredis.aioredis.FakeRedis(decode_responses=True)` 内存实现，接口与 `redis.asyncio` 一致；进程重启后验证码清空属于预期行为。
- **生产环境**：切换为真实 Redis，建议开启持久化策略以免验证码批量丢失时影响登录体验（丢失后重新获取即可，非强一致数据）。
- **容量估算**：单条验证码约 50 字节（键 + 值 + Redis 元数据），按 300 秒 TTL 自动回收；并发登录/获取验证码峰值下无需额外淘汰策略，仍建议配置 `maxmemory-policy allkeys-lru` 兜底。
- **监控建议**：监控 `evicted_keys`、`expired_keys`、内存使用量；验证码键前缀 `captcha:` 可用于 `SCAN` 统计与排查。
- **安全提示**：验证码值为一次性使用（校验成功后 `DEL`）；生产环境 Redis 应启用密码认证与内网访问，禁止暴露公网。

### 6.6 二期预留（只在文档记录，本期不落库/不实现）

以下键模式仅为后续扩展候选，**当前代码未实现**，不得视为已存在：

| 候选键模式 | 用途 | 备注 |
|---|---|---|
| `session:{user_id}:{jti}` | 若未来引入 refresh token / 服务端会话 | 需先评审 PRD 非目标项 |
| `ratelimit:{endpoint}:{user_id}` | 接口限流 | 当前无接口限流实现 |
| `perm:{user_id}` | 权限缓存 | 与 PRD §3.7 “权限实时读库不缓存”冲突，除非需求变更否则不引入 |

---

## 七、初始化数据设计

### 7.1 RBAC 初始数据

| 数据 | 数量 | 说明 |
|---|---|---|
| 角色 | 2 | `admin`（管理员）、`operator`（运营人员） |
| 权限点 | 49 | 按 PRD V3 §3.4 全量清单：用户 4、角色 5、权限 4、供应商 5、模型 4、Prompt 5、知识库 10、工具 6、Agent 6 |
| 角色权限 | 49 + 9 = 58 条 | `admin` 授予全部 49 个；`operator` 授予 9 个只读权限：`user:list`、`role:list`、`permission:list`、`agent:list`、`model:list`、`provider:list`、`prompt:list`、`knowledge:list`、`tool:list` |
| 用户 | 1 | `admin / 123456`，`email=admin@example.com`，`is_superuser=1`，绑定 `admin` 角色 |

> **说明**：当前仓库 `init_data.py` 中的 `PERM_DEFS` 仍为旧的 12 项权限（含 `user:update`、`role:assign` 及模块通配编码 `agent:*` 等）；按 PRD V3 §3.4 / §6.7 与 `rbac-plan.md` §7.4，实施 RBAC 改造时需将其替换为 49 项并增加幂等升级逻辑。本次交付的 `init_data.sql` 按目标 49 项生成，可直接用于 MySQL 初始化；`init_data.py` 的升级由 RBAC 实现阶段完成。演示业务数据与 `init_data.py` 一致，RBAC 权限数据以 PRD V3 §3.4 的 49 项为准。`init_data.sql` 中的固定主键 ID 仅用于空库初始装载；按 `code` 同步的运维/升级逻辑（`init_data.py`）不得依赖这些固定 ID（PRD V3 §3.4：ID 由数据库自增生成，代码中只以 `code` 为准）。

### 7.2 演示业务数据（与 `init_data.py` 一致）

| 表 | 条数 | 说明 |
|---|---|---|
| `model_providers` | 5 | OpenAI、Anthropic、阿里云通义千问、智谱 AI、DeepSeek |
| `models` | 10 | 含 `gpt-4o` 默认模型等 |
| `prompts` | 4 | 智能客服、代码审查、文案润色、多语言翻译 |
| `prompt_versions` | 4 | 每个 Prompt 1 个初始版本 |
| `knowledge_bases` | 3 | 产品帮助中心、公司规章制度、技术知识库 |
| `documents` | 4 | 对应 3 个知识库的 4 个文档 |
| `segments` | 8 | 每文档 2 个分段 |
| `tools` | 4 | 天气查询、网络搜索、计算器、代码执行器 |
| `agents` | 4 | 智能客服、代码审查、营销文案、数据分析助手 |
| `agent_versions` | 4 | 每个 Agent 1 个初始版本 |

### 7.3 脚本执行顺序

```bash
# 1. 建库建表（MySQL）
mysql -u root -p < docs/design/db/script.sql

# 2. 初始化数据（幂等，可重复执行）
mysql -u root -p < docs/design/db/init_data.sql

# 3. 验证
mysql -u root -p -e "USE chenguang; SHOW TABLES; SELECT COUNT(*) FROM permissions;"
```

> 本地 SQLite 开发环境不需要执行以上 SQL：运行 `python init_data.py`（或 `start.bat`）由 ORM 自动建表并初始化演示数据。本次交付的 `script.sql` / `init_data.sql` 面向 MySQL 8.0+，不保证可在 SQLite 直接执行（`INSERT IGNORE`、`JSON`、`ON UPDATE CURRENT_TIMESTAMP` 等语法为 MySQL 专用）。

---

## 八、SQLite 开发环境说明

### 8.1 当前实现

- `src/core/config.py` 中 `DATABASE_URL` 固定为 `sqlite+aiosqlite:///./chenguang.db`。
- 开发 SQLite 库由 ORM `Base.metadata.create_all` + `init_data.py` 建立，不使用 `script.sql` / `init_data.sql`；开发库当前仍为旧 12 项权限，RBAC 实施阶段由 `init_data.py` 同步为 49 项。
- `src/infra/redis_cache.py` 使用 `fakeredis.aioredis.FakeRedis`。
- `bootstrap_db.py` 负责本地 SQLite 库的建库/迁移/损坏重建；`init_data.py` 负责幂等演示数据。

### 8.2 两种引擎的注意点

| 差异点 | SQLite（开发） | MySQL（生产） | 处理方式 |
|---|---|---|---|
| 主键自增 | 仅 `INTEGER PRIMARY KEY` 支持 | `BIGINT AUTO_INCREMENT` | ORM `BigInteger().with_variant(Integer, "sqlite")` |
| JSON 类型 | 存储为文本 | 原生 JSON 类型 | ORM `JSON` 列两端兼容 |
| 布尔类型 | `BOOLEAN` 存储为 0/1 | `TINYINT(1)` | ORM `Boolean` 兼容 |
| 浮点 / Decimal | 弱类型 | 精确 DECIMAL | 价格、成功率在 MySQL 使用 DECIMAL |
| `ON UPDATE CURRENT_TIMESTAMP` | SQLite 不支持，由 ORM `onupdate=now()` 维护 | 经 `script.sql` 建表时由数据库层维护；若经 Alembic/ORM 建表则 DDL 无 ON UPDATE 子句，`updated_at` 由 ORM `onupdate` 维护 | ORM 与 DDL 双重保证 |
| 外键约束 | 当前开发环境未开启 `PRAGMA foreign_keys=ON`，外键与 `ON DELETE CASCADE` 在 SQLite 下不强制生效 | InnoDB 默认强制 | 生产以 MySQL 为准；如需本地验证级联需在数据库连接事件中开启该 PRAGMA |
| 字符集 / 大小写 | 英文大小写默认敏感（取决于 collation） | `utf8mb4_unicode_ci` 大小写不敏感 | 用户名/邮箱唯一性判断在 MySQL 下大小写不敏感 |

### 8.3 上线切换步骤（建议）

1. 在生产 MySQL 创建库与账号（最小权限原则，仅授予 `chenguang` 库所需 DML/DDL 权限，应用账号不授予 DROP）。
2. 执行 `script.sql` 建表；如后续使用 Alembic 管理增量变更，先执行 `alembic stamp head` 对齐基线。
3. 执行 `init_data.sql` 初始化角色、权限、管理员与演示数据。脚本分为两段事务：第 1~4 节为 RBAC 基础数据（以第一个 `COMMIT` 结束），第 5~10 节为演示业务数据（独立事务）。如生产环境不需要演示数据，只需执行到第 4 节后的第一个 `COMMIT` 为止（保留头部的 `SET NAMES` / `USE` 行）。
4. 先按 PRD V3 §6.4 改造 `src/core/config.py`：现有 `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` 配置项尚未接入 `DATABASE_URL`（当前该属性固定返回 SQLite 连接串），需启用这些配置并按环境返回 `mysql+asyncmy://...` 连接串。
5. 启动后端验证 `/health` 与登录接口。
6. 将 Redis 从 fakeredis 切换为真实 Redis，验证验证码流程。

---

## 九、安全、性能与运维

### 9.1 安全

| 项 | 措施 |
|---|---|
| 密码存储 | `users.hashed_password` 使用 bcrypt（`password_utils.py`），数据库不存明文 |
| 权限判定 | 服务端实时校验；前端隐藏仅作体验优化（PRD V3 §4.3） |
| API 密钥 | `model_providers.api_key` 建议在应用层加密后存储；不写入日志；数据库备份需加密或脱敏 |
| JWT | 无状态令牌，不落库；当前密钥硬编码在 `src/utils/jwt_utils.py`，RBAC 实施阶段按 PRD V3 §6.4 / rbac-plan §8.4 移入配置（`JWT_SECRET_KEY`、`JWT_EXPIRE_MINUTES`），生产环境必须覆盖开发默认值 |
| 上线前必做 | 修改 `admin` 默认口令（`init_data.sql` 预置为 `123456`）；删除或替换演示供应商的 `sk-demo-*` 密钥后再启用；确认 JWT 密钥已从开发默认值改为生产密钥；验证码键仅存一次性校验码，Redis 上线后开启认证与内网隔离 |
| 数据库账号 | 应用使用独立账号，禁止 root；生产禁止公网访问 |
| 备份 | 每日全量 + binlog 增量；恢复演练纳入上线清单 |
| 审计 | `created_by` / `uploaded_by` 字段仅记录用户名；完整审计日志属于尚未实现的模块（PRD V3 §4.4.6） |

### 9.2 性能

- 权限判定每次请求固定 3 条 selectin 查询（用户 → 角色 → 权限），当前规模可接受；相关唯一索引/主键均已建立。
- 高频查询建议索引：`documents(knowledge_base_id)`、`segments(knowledge_base_id)`、`segments(document_id)`、`prompt_versions(prompt_id)`、`agent_versions(agent_id)`、`agents(model_id)`、`models(provider_id)` 均已建索引。
- `segments.content`、`prompts.content`、`prompt_versions.content` 为 TEXT，列表查询应避免 `SELECT *` 拉取大字段。
- `knowledge_bases.document_count` / `segment_count`、`agents.call_count_7d` / `success_rate`、`tools.call_count_7d` 等为统计冗余字段，由业务写入时维护，读取时无需聚合。
- 后续向量检索（RAG）需要独立向量存储/索引方案，当前关系表未包含向量列（需在知识库模块迭代时评审）。

### 9.3 运维

| 项 | 建议 |
|---|---|
| 字符集 | 统一 `utf8mb4`，避免 emoji 或生僻字写入失败 |
| 时区 | 应用与数据库统一时区；`DATETIME` 不带时区，建议全栈统一使用本地时区或 UTC 并记录约定 |
| 慢查询 | 开启 `slow_query_log`，阈值为 1s 起 |
| 连接池 | SQLAlchemy 配置 `pool_size`、`max_overflow`、`pool_recycle`（MySQL 8 默认 `wait_timeout` 8h） |
| 迁移 | 使用 Alembic；生产变更前先备份，禁止直接手工改表（应急除外） |

---

## 十、验收与一致性检查

| 编号 | 检查项 | 结果 |
|---|---|---|
| D-01 | 表数量 | 15 张（13 主表 + 2 关联表），与 ORM `Base.metadata` 一致（不含 `alembic_version`） |
| D-02 | 主键/时间戳 | 所有主表 `id` 自增 + `created_at` / `updated_at`；关联表复合主键 |
| D-03 | 外键行为 | 11 条外键约束，10 处 CASCADE、1 处 SET NULL（`agents.model_id`）——按表统计：`user_roles` 2、`role_permissions` 2、`models` 1、`prompt_versions` 1、`documents` 1、`segments` 2、`agents` 1、`agent_versions` 1，合计 11 |
| D-04 | 唯一约束 | `users.username`、`users.email`、`roles.code`、`permissions.code`、`models.model_id`、`tools.name` 共 6 处唯一 |
| D-05 | 权限种子 | 49 个权限点；`admin` 49 条、`operator` 9 条角色权限 |
| D-06 | 管理员账号 | `admin / 123456`（bcrypt），`is_superuser=1`，绑定 `admin` 角色；执行 `init_data.sql` 后应能使用 `admin / 123456` 完成登录接口验收 |
| D-07 | 幂等性 | `init_data.sql` 全部 `INSERT IGNORE`，对由 `script.sql` 新建的空库可重复执行；**仅适用于全新空库**，存量旧种子库升级走 RBAC 实施阶段的 `init_data.py` 按 `code` 幂等同步（rbac-plan §7.4） |
| D-08 | 脚本可执行性 | MySQL 8.0+ 语法；建表顺序满足外键依赖；使用 `utf8mb4`。当前环境无 MySQL 实例，已按 MySQL 8.0 语法静态核对（15 表 / 11 FK / 6 UQ / 9 索引）；上线前建议用 `docker/docker-compose.yaml` 的 MySQL 8 实际执行 `script.sql` + `init_data.sql`（含重复执行）并记录结果 |
| D-09 | 初始化脚本假设 | `init_data.sql` 固定主键 ID，假定目标库由 `script.sql` 新建且表为空；对已有数据的库请使用 `init_data.py` 的升级逻辑。脚本中的 `NOW()` 按 MySQL 会话时区计算。 |
| D-10 | 图表产物 | `er-conceptual.png`（5220×3165，SVG 内容 1660×901 CSS px 按 3x 光栅化）、`er-physical.png`（7980×6063，SVG 内容 2580×1867 CSS px 按 3x 光栅化）；标题与全部 13/15 个实体完整可见、无裁切，内容包围盒四周留白对称（实测 PNG 边距 概念图 L120/T128/R120/B121、物理图 L120/T128/R120/B121 px）；HTML 中 `text-align:center` / `margin:0 auto` 居中，报告内使用 `<p align="center">` 居中展示 |
| D-11 | 图表质检 | diagram-design `self_check.py --offline` 与 `verify_geometry.py` 均 0 finding；PNG 导出后另以像素包围盒复核完整性、有效倍率与居中边距 |
| D-12 | Redis 键空间 | `captcha:{uuid}` 为 String，TTL 300 秒，校验成功后 `DEL`，与 `CaptchaService` 一致 |
| D-13 | SQLite 开发库一致性 | 本地 `chenguang.db` 由 ORM + `init_data.py` 建立，与 MySQL 目标 15 张表同构；旧 12 权限在 RBAC 实施阶段同步为 49 项 |

---

## 十一、文件清单

| 文件 | 说明 |
|---|---|
| `docs/design/db/script.sql` | MySQL 8.0+ 建库建表脚本（15 张表、索引、外键、注释） |
| `docs/design/db/init_data.sql` | MySQL 初始化数据脚本（49 权限点、2 角色、admin 用户、演示业务数据，幂等） |
| `docs/design/db/DATABASE_DESIGN.md` | 本数据库设计报告 |
| `docs/design/db/er-conceptual.png` | 概念数据模型 ER 图（高清 PNG，5220×3165，居中） |
| `docs/design/db/er-physical.png` | 物理数据模型 ER 图（高清 PNG，7980×6063，居中） |
| `docs/design/db/er-conceptual.html` | 概念模型源文件（自包含 HTML + 内联 SVG，居中显示） |
| `docs/design/db/er-physical.html` | 物理模型源文件（自包含 HTML + 内联 SVG，居中显示） |

---

## 十二、遗留事项与待确认

### 12.1 需需求方确认（附建议口径）

| 编号 | 事项 | 现状与建议口径 |
|---|---|---|
| Q-01 | `init_data.py` 权限升级 | 当前 `init_data.py` 仍为旧 12 项权限；建议本次只交付 SQL 目标口径（49 项），`init_data.py` 替换与幂等升级留待 RBAC 实现阶段（PRD V3 §3.4/§6.7、rbac-plan §7.4）。请确认是否同意 |
| Q-02 | 演示业务数据去留 | 建议保持现状：`init_data.sql` 保留第 5~10 节演示数据；生产环境如不需要，只执行到第 4 节后的第一个 `COMMIT`（脚本已拆分为两段事务，头部有说明）。请确认是否同意 |
| Q-03 | 向量存储方案 | 建议本期不纳入 15 张表，向量表/向量索引留待知识库 RAG 迭代时评审（与 PRD 现状一致）。请确认是否同意 |
| Q-04 | 固定 ID 与幂等边界 | 建议接受：`init_data.sql` 固定主键仅适用于由 `script.sql` 新建的空库，可重复执行；存量库升级走 `init_data.py` 按 `code` 幂等同步。请确认是否接受 |
| Q-05 | 交付与提交流程 | 待需求方明确回复“通过”并提供 commit 消息后，按 `rongchuang-review-commit-push` 仅提交 `docs/design/db/` 下 7 个交付文件。请确认 |

### 12.2 已知约定与后续阶段处理

| 项 | 说明 |
|---|---|
| `init_data.py` 权限清单未同步 | 当前 `init_data.py` 仍为旧 12 项权限；PRD V3 §3.4/§6.7 要求的 49 项替换与幂等升级需在 RBAC 实现阶段完成，本交付仅给出目标 SQL |
| 未实现模块的表 | 对话日志、数据统计、API Key、审计日志、告警规则、系统配置的表结构待对应模块立项后补充（PRD V3 §4.4.6） |
| `is_current` 唯一性 | `prompt_versions` / `agent_versions` 的 `is_current` 唯一性由应用层保证，数据库未建唯一约束 |
| 版本号/位置号唯一约束（优化项） | `prompt_versions(prompt_id, version)`、`agent_versions(agent_id, version)`、`segments(document_id, position)` 当前未建唯一约束，与 ORM 现状一致，重复由应用层保证；如后续收紧可登记为优化项 |
| 索引未在图中呈现 | 物理 ER 图展示字段、主键/外键、唯一约束与 `ON DELETE` 行为；普通索引 `idx_*` 未逐一画入图中，详见 §5.4 索引汇总表 |
| 演示数据 | `init_data.sql` 包含初始化演示数据；生产上线如不需要可只执行脚本第 1~4 节 RBAC 部分（到第一个 `COMMIT` 为止） |

---

## 十三、参考文档

- `docs/prd/PROJECT_SPEC_V3.md` — 辰光 Agent 平台需求文档 V3.0（全量整合版）
- `docs/design/plans/rbac-plan.md` — RBAC 认证与授权模块设计计划书 V1.0
- `src/modules/*/model.py` — SQLAlchemy ORM 模型（物理表结构事实来源）
- `init_data.py` — 当前种子数据脚本
- `bootstrap_db.py`、`src/core/config.py`、`src/infra/redis_cache.py` — 本地开发运行环境
