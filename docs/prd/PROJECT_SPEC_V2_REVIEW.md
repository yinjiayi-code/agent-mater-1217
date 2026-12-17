# PROJECT_SPEC_V2 自审报告（编写者审查）

- 被审文档：`docs/prd/PROJECT_SPEC_V2.md`
- 审查日期：2026-12-17
- 审查人：编写者（系统分析员）
- 审查依据：`docs/PROJECT_SPEC.md`、现有前后端代码（`src/`、`app/`、`init_data.py`、`test/`）

## 一、审查方法

1. 逐条对照现有代码核对 PRD 中描述的功能现状、路由路径、请求/响应结构与文件位置；
2. 对照业务方确认的两项决策（授权粒度选 A；实现方案选方案一）检查范围是否一致；
3. 用脚本遍历 `src/modules/*/api.py` 的全部路由，与 FR-AZ-06 权限矩阵逐条比对；
4. 检查验收标准是否可测试、是否存在互相矛盾的表述；
5. 由独立审查代理（Builder Check）以"接手实现的工程师"视角通读文档，列出仍会迫使其猜测且猜错会影响方案的问题（见第五节）。

## 二、审查结论

**结论：通过**（发现的问题均已修订；无阻断性缺陷）。待业务方评审确认后方可进入实现阶段。

## 三、发现的问题与处理

| 编号 | 级别 | 问题 | 处理 |
|---|---|---|---|
| R-01 | 重要 | FastAPI 的 `OAuth2PasswordBearer(auto_error=True)` 在缺少 Authorization 头时会先返回默认 401 `{"detail": "Not authenticated"}`，与 PRD 约定的 body `{"code": 401, ...}` 不一致 | 已在 6.2 节明确改为 `auto_error=False`，由 `get_current_user` 统一抛出带 `http_status=401` 的 `BizException`（见 R-10 修正位置） |
| R-02 | 重要 | 现有代码中存在 `BizException("字符串消息")` 的位置参数调用（如角色模块），`BizException` 增加 `http_status` 参数时需保持前两个位置参数兼容 | 已在 6.2 节注明保持 `(code, message)` 位置参数兼容 |
| R-03 | 重要 | 6.4 节旧权限升级规则表述含糊（"删除旧通配"与"可保留旧通配"并存），且未说明 `role:assign`/`user:update` 的去向 | 已统一：`role:assign` 改授 `role:assign_permission`；`user:update` 无对应接口直接丢弃；旧模块通配降级为对应 `*:list`；admin 补全；operator 补只读；其他角色自定义权限保持 |
| R-04 | 一般 | 模型管理菜单同时包含 `/models/providers`，仅用 `model:list` 控制会使只有 `provider:list` 的用户看不到入口 | 已在 FR-FE-03 明确菜单显示条件与路由权限 |
| R-05 | 一般 | 前端刷新后 `GET /users/me` 异步加载期间，菜单/路由判断存在闪烁或误判风险 | 已在 FR-FE-02 增加加载态与失败降级要求 |
| R-06 | 核对项 | 接口权限矩阵与现有路由是否一致 | 已用脚本逐模块核对：现有 12 个模块路由文件共 76 个路由，加 `/health` 共 77 个路由（4 个公开接口、73 个受保护接口）；矩阵路径仅 `/roles`、`/permissions` 的尾斜杠写法差异，方法与权限码全部对应，无遗漏或错配 |
| R-07 | 核对项 | 知识库上传接口已注入 `get_current_user` | 已按实际代码修正 4.2 节备注：参数名为 `user`，`current_user` 是传给 Service 的值 |
| R-08 | 核对项 | 对话日志、数据统计、API Key、审计日志、告警规则、系统配置无后端模块 | 已在范围与非目标中说明，前端保持现状，菜单仅要求登录可见 |
| R-09 | 核对项 | 智能助手仅做规划，是否有误纳入本期实现内容 | 确认：本期无表、无路由、无代码、无菜单改动，仅记录预留权限码 `assistant:use` 与二期待决问题 |
| R-10 | 一般 | `oauth2_scheme` 实际定义在 `src/utils/jwt_utils.py`（`deps.py` 只是导入），6.2 节把它写成在 `deps.py` 修改会误导实现 | 已将 `oauth2_scheme` 的改动移入 `jwt_utils.py` 行 |
| R-11 | 一般 | 用户模块没有用户信息更新接口，1.1 节"三套 CRUD"表述不准确 | 已改为如实描述（角色、权限完整 CRUD；用户无更新接口） |
| R-12 | 一般 | 前端已有 `apiSystemService.getCurrentUser()` 调用 `/users/me`，6.3 节再在 auth 服务新增会造成重复 | 已在 6.3 节注明以 `authService.getCurrentUser()` 为准，原方法复用或移除 |
| R-13 | 一般 | 已排查绕过 `apiClient` 的直接 `fetch`：`app/src/pages/model/Test.tsx:96` 直连不存在的 `/api/v1/chat/stream`，且读取错误的 `localStorage['token']` | 已在风险表明确记录为失效代码，本期不要求修复 |
| R-14 | 一般 | 安全：`deps.py`、`jwt_utils.py` 均用 `print` 输出完整 token/payload，PRD 只提到 `AuthService` 的 token 日志 | 已在 6.2 节补充移除/脱敏要求 |
| R-15 | 一般 | 1.1 节称业务模块"通过测试"，但 `test/` 下仅有 jwt、password、上传示例测试；且 `test/test_jwt.py::test_my_token` 的硬编码 token 已于 2026-03-17 过期，当前即失败 | 已修正 1.1 节表述；在 6.5 节新增"既有测试基线"要求实现时修正该用例，保证 `pytest` 全量通过 |
| R-16 | 一般 | AC-09 要求"以只读角色登录"验证，但种子脚本只预置 admin 用户，无可用只读账号 | 已明确由 admin 在页面新建用户并分配 `operator` 角色，不额外预置演示账号 |

## 四、待业务方确认的点

1. 6.4 节旧角色权限迁移规则（`role:assign` 改名迁移、`user:update` 丢弃、旧模块通配降级为只读 `list`）是否符合预期；
2. FR-FE-03 中一期必须覆盖的页面范围是否足够；
3. 智能助手二期范围描述是否与业务预期方向一致（本期不实现）；
4. JWT 未配置时的开发默认密钥沿用现有硬编码值（保证已有 token/`.env` 不变，生产必须覆盖），是否认可。

## 五、独立 Builder Check 记录

**审查方式**：由独立审查代理以"接手实现的工程师"视角阅读 `docs/prd/PROJECT_SPEC_V2.md` 并核对代码。

**返回的问题与处理**：

| 序号 | Builder 提出的问题 | 处理 |
|---|---|---|
| 1 | 其他角色持有的 `role:assign`、`user:update` 如何迁移未说明，与"删除旧码/保留自定义权限"矛盾 | 编写者裁定并写入 6.4 节：`role:assign` → `role:assign_permission`；`user:update` 丢弃（R-03），列入待业务方确认 |
| 2 | JWT 默认密钥是否沿用旧值；`test_my_token` 当前已失败，"全量测试通过"如何算 | 编写者裁定：默认值沿用旧硬编码值（FR-AUTH-03 已写明）；6.5 节新增第 7 条，实现时修正该过期用例（R-15），列入待业务方确认 |
| 3 | 只读角色验证账号来源（种子脚本只有 admin） | 编写者裁定：测试时由 admin 在页面新建用户并分配 `operator` 角色，AC-09 已写明（R-16） |
| 事实核对 | `oauth2_scheme` 在 `jwt_utils.py`；上传接口参数名是 `user`；用户模块无更新接口；前端已有 `getCurrentUser`；直接 `fetch` 的失效调用；业务模块无自动化测试；路由 77 条（含 `/health`）与矩阵一致 | 均已修订入 PRD（R-06、R-07、R-10 ~ R-15） |

**结论**：无剩余"不知道就无法动手规划"的阻断问题；3 个需业务方确认的裁定项已列入第四节。
