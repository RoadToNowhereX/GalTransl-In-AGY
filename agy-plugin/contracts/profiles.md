# 模型配置、凭据和旧数据

[返回总计划](../PLAN.md) · [操作清单](gui-operations.json) · [写入规则](bridge.md)

S01 至 S03 是阶段 2 的新后端子系统。只复用原表单、供应商清单、模型协议和登录流程。`desktop/src/lib/api.ts` 现有配置增删改查读写前端存储，**不是**后端 CRUD。`server._read_backend_profiles` 和 `_write_backend_profiles` 引用了未定义的 `_BACKEND_PROFILES_PATH`，`Service.run_job_async` 找不到名称时仍可能沿用项目配置。两者均不可作为插件的解析路径。

## 1. 数据模型

`D = GALTRANSL_DATA_DIR`，见[运行目录](runtime.md)。由新增 `GalTransl/ModelProfiles.py` 独占存储与解析，通过 `RuntimePaths` 取目录。`D/models/profiles.v1.json` 存下列非秘密数据；写入用单写锁、`revision` 比较及同目录原子替换。`profile_id`、`connection_id` 为服务端生成的 UUID4 hex，重命名不变，复制重新分配。以下为结构示例，未配置凭据的连接处于待补全状态：

```json
{
  "schema_version": 1,
  "revision": 7,
  "profiles": [{
    "profile_id": "123456789abc4def8123456789abcdef",
    "revision": 2,
    "name": "novel",
    "kind": "OpenAI-Compatible",
    "connections": [{
      "connection_id": "987654321abc4def8123456789abcdef",
      "apiFormat": "openai-chat-completions",
      "endpoint": "https://example.invalid/v1",
      "modelName": "example",
      "credential_ref": null
    }],
    "options": {},
    "proxies": []
  }],
  "defaults": {"translator": null, "agent": null, "subagent": null, "gendic": null},
  "projects": {},
  "sessions": {"translation": {}, "extraction": {}}
}
```

- `kind` 映射现有 `OpenAI-Compatible`、`SakuraLLM`；`options` 仅存 `BackendConfigEditor` 非敏感白名单字段。代理单独以稳定 ID 和凭据引用保存。`apiFormat` 复用 `ModelAPI.py` 常量，不从显示名推断。主键唯一、显示名去空白后唯一；删除前列出受影响绑定，未解除时返回 `PROFILE_IN_USE`。
- 绑定使用判别联合 `{"source":"profile","profile_id":"…","revision":2}`、`{"source":"default"}` 或 `{"source":"project"}`。配置表里存 ID，调用时附当前配置版本；默认选择附绑定表版本，后端在同一锁内解析为具体 ID 和版本。项目以 `project_storage_key` 为键，会话按类型、项目或游戏、会话 ID 隔离。项目自身凭据来自用户明确选定的配置文件。
- 新增本机凭据服务：`keyring` 加入 `requirements.txt` 并收集对应系统后端；只允许 Windows Credential Manager、macOS Keychain 或系统 Secret Service。服务名 `GalTransl.AGY`，账户用随机 `credential_ref`，绑定所属数据实例、连接和目的端。不可用时只允许本次进程临时录入，明确告知重启需重填，不写明文备用文件。原 Codex 登录继续使用原认证模块和插件私有用户目录，OAuth 回调只在本机处理。
- GUI 只接收允许编辑的非秘密字段和 `has_secret`。凭据录入成功后返回一次性 `receipt_id`，由下一次草稿更新、项目补丁或登录完成操作消费。敏感字段采用 `keep`、`replace(receipt_id)`、`clear(明确确认)`，缺省和旧掩码只保留，空字符串不等于删除。先写新凭据，配置提交成功才清理无引用的旧值；失败回收临时凭据。换端点或代理目标要求重新授权，不把原密钥发往新地址。
- 脱敏覆盖 `backendSpecific` 和全局配置里的 `tokens[].token`、API Key、密码、代理用户名/密码、URL 认证信息和敏感查询、认证头、Cookie、OAuth 回调与令牌。未知供应商字段默认不回传。模型可见列表仅给配置 ID、名称、协议、模型和可用状态。请求录制、异常、调试输出、历史事件、YAML 预览和草稿同样检查；不向模型返回 `credential_ref` 或 `receipt_id`。

## 2. 本机凭据窗口

阶段 2 选用独立的 Python/Tk 图形助手，不在 HTTP 工作线程或 Node stdio 进程内起 GUI。随包发布 `backend/galtransl-prompt.exe`（其他平台使用对应可执行文件，macOS 随签名应用包），源码态用同一入口。助手只负责一次交互，不加载模型客户端。主线程创建 Tk 并运行事件循环，Windows 使用无控制台启动方式。PyInstaller 收集 `_tkinter`、Tcl/Tk 脚本和平台库，逐平台验证，不假设系统 Python 自带 Tk。

1. GUI 按钮调用 `profile.credential`，后端根据授权和下表校验目标，返回 `{prompt_id,state:"pending"}`，同一视图只保留一个活动提示。Python 启动固定路径助手，用两条仅父子持有的匿名管道传入规范化的显示信息、收回长度受限的单次结果；不通过命令行、环境、临时文件、剪贴板或普通日志传密钥。不要依赖无控制台程序的 `sys.stdout`；Windows 显式传递可继承的管道句柄，POSIX 仅传指定文件描述符。
2. 窗口显示产品、配置名、用途、已解析目标主机和协议，不渲染调用方提供的任意富文本。按指针所在屏幕工作区居中，无法确定时交给窗口管理器。映射后请求一次焦点，不持续置顶；焦点被拒绝时 GUI 保留“等待本机窗口”与取消入口。密钥框掩码显示，禁用复制，允许用户粘贴。Esc、关闭、父进程断开、`profile.credentialCancel` 或 120 秒超时均销毁窗口和未用结果。
3. GUI 每秒短查 `profile.credentialStatus`，状态为 `pending/ready/cancelled/expired/unavailable`。只有原视图的 `ready` 返回 `{receipt_id,expires_in}`，从录入完成起有效 60 秒。重复查询不续期。服务端将票据绑定实例、视图、用途、目标和基准版本，消费时复核并原子作废。取消与完成竞争只允许一次成功；重复业务操作按 `operation_id` 返回原回执。无图形会话、无 Tk、过期或窗口异常时报告具体原因，不回退到 MCP 明文输入。

| `scope` | 允许的 `field` | `target` 封闭字段与检查 |
| --- | --- | --- |
| `profile_draft` | `api_token`、`proxy_username`、`proxy_password` | `draft_id,draft_revision` 加 `connection_id`（令牌）或 `proxy_id`（代理），行必须属于该草稿。 |
| `project_config` | 同上 | `project_id,config_file_name,revision` 加已存在的连接或代理行 ID。新行先经 `config.preview` 在本机创建短期 `preview_id`，目标附该 ID 并在保存时校验同一变更集。 |
| `codex_callback` | `callback_url` | 仅 `loginId`，必须与原视图正在等待的登录匹配。`auth.complete` 在后端消费票据，交给原 `callbackUrl` 校验逻辑；不写入密钥环或草稿。 |

所有目标由后端从指定记录推导真实端点、协议和代理，不允许 `target` 再带 URL、凭据或路径。`secrets` 是 `{field,connection_id或proxy_id,action,receipt_id?}` 数组，`replace` 必须带票据；`keep/clear` 禁止带票据。项目 `preview_id` 及新行映射 5 分钟过期，过期后重新预览。`keyring` 不可用时允许在此窗口录入仅本进程有效的密钥；窗口不可用时只能选已配置连接或宿主翻译。

## 3. 未保存配置的试用

模型草稿由 Python 后端保存在内存，按视图隔离，10 分钟无操作过期。它与 H08 的 `draft.save`、偏好库和已保存模型配置分开。取消、视图租约失效或后端退出时释放临时凭据；不会用“恢复草稿”恢复明文。所有操作对应[GUI 允许表](gui-operations.json)。

| 顺序 | 操作 | 返回与约束 |
| --- | --- | --- |
| 1 | `profile.draftCreate` | 新建仅传 `kind`；编辑须同时传 `profile_id,revision`，继承原凭据引用但不复制秘密。返回 `draft_id,draft_revision:1` 和非敏感投影。 |
| 2 | `profile.draftUpdate` | 在指定 `draft_revision` 上提交非敏感字段变更，后端为新连接和代理分配稳定 ID。调用第 2 节录入后，再用 `changes:[]` 和 `secrets` 将票据换为仅该草稿可用的内存值。每次成功版本加一，过期版本返回 409。端点、协议或代理变化清除相关测试状态和凭据授权。 |
| 3 | `profile.models`、`profile.test` | 已保存配置传 `binding,connection_id`；试用传 `draft_id,draft_revision,connection_id`，两组互斥。服务端复核目标并冻结本次快照，测试只发往用户确认的连接，返回模型列表或脱敏的连通结果与版本。测试不更改默认值、持久化或发送正文；有费用的探测需在按钮旁说明。旧版本结果不应用到新草稿。 |
| 4 | `profile.create` 或 `profile.save` | 新建传 `name,draft_id,draft_revision`；更新还核对路径 `profile` 与原 `revision`。再次核对所有目标和凭据；在单写锁内提交并销毁草稿。失败保留非敏感草稿，冲突要求重新载入，不能重复消费票据。 |
| 5 | `profile.draftDiscard` | 幂等丢弃，丢弃后访问返回 `DRAFT_EXPIRED`；已保存配置、原绑定与原密钥不受影响。 |

验收至少覆盖：未保存连接拉模型、临时口令测试后取消、双视图交叉使用票据、目标变化、旧探测迟到、登录回调重复、撤销与超时竞争，以及无 GUI 会话时拒绝录入。窗口焦点、双屏、缩放、关闭和打包依赖必须用目标平台实测，自动化只使用假凭据。

## 4. 各调用点如何取配置

在本机 HTTP 处理器校验身份和任务用途后调用同一 `resolve_profiles`。GUI 只发 `bindings`，字段为下表角色名，值为上述绑定。按需解析，不因未用的 GenDic 缺密钥阻断普通聊天。解析后的原生对象只在后端内存消费，不进 JSONL、任务详情或工具结果。已有凭据只发至绑定的提供商。任务运行期间配置快照固定，重新打开会话时重新解析。

| 入口 | 字段与优先级 | 本机解析位置 |
| --- | --- | --- |
| `POST /api/jobs` 正文 | `translator`：显式配置、显式项目自身或跟随翻译器默认三选一 | `JobRegistry.submit` 入队前检查，`Service` 只用已解析快照。宿主正文禁止传模型绑定。 |
| `POST /api/jobs` 的 `GenDic` | `gendic` 专属；仅未指定专属时继承 `translator` | 所有入口共用同一解析，不再由 `submitJob` 把原始配置塞回请求。 |
| `POST /api/projects/:id/name-table/ai-translate` | `names` 指定配置；未选时继承 `translator` | 开启 SSE 前解析，错误返回结构化响应，禁止扫描其他配置兜底。 |
| `/api/agent/start`、`message`、`answer`、`permission`、`queue/send` | `agent` 用会话绑定或主 Agent 默认；`subagent` 未指定才继承主 Agent。另带 `translator`、`gendic` 引用和正文 `mode` | 改 `getAgentTranslatorBackendContext` 与后端 `AgentState` 构造；`Agent/tools/jobs.py` 不得回退到主 Agent 配置。子任务启动时解析各自引用；宿主正文只生成交接单。审批和答复必须匹配待处理项。 |
| `/api/extraction/message`、`queue-send` | `extraction` 用 `useModelProfile` 的会话绑定，未指定继承主 Agent 默认 | `Extraction/http.py` 在 `runtime.start`、`queue_action` 前解析。其余队列编辑、回答、停止不携带凭据。 |
| `/api/openai-models`、模型可用性测试 | 第 3 节的绑定或已接收凭据的模型草稿，加 `connection_id` | 只允许已确认的连接，不能通过查询参数替换目标、代理或认证头。 |

配置引用不存在、版本落后、未设置默认、密钥不可用分别返回 `PROFILE_NOT_FOUND`、`PROFILE_STALE`、`PROFILE_REQUIRED`、`CREDENTIAL_REQUIRED`。先验证再发请求，不因失败尝试其他配置或 API。修复原 `/api/backend-profiles*` 路由及 `Service.py`、姓名翻译的名称读取：替换未定义常量和 YAML 辅助函数为同一存储的兼容适配；旧名称明确指定但不存在时失败。旧的完整 `backend_profile_data` 只在原桌面/浏览器路径接受，已有内联配置优先；禁止插件混传引用和明文。

## 5. 三端兼容与导入

不共享浏览器存储。桌面与浏览器沿用原键、同步 getter、内联提交与旧项目文件格式。插件不直接读桌面 WebView 的存储；新增原端显式导出和插件端预览导入，导出仅包含非秘密结构和绑定。导入后补录凭据，旧环境可继续使用。旧会话、记忆与字典的本机导入见运行目录契约。

| 旧键或状态 | 转换规则 |
| --- | --- |
| `galtransl-backend-profiles` | 逐名称生成 ID，分离密钥；同名不同内容要求用户处理。生成稳定的旧名到 ID 对照，重复导入同一条不重复创建。 |
| `galtransl-backend-profile` 的项目映射 | 无键或 `__default__` 为 `default`；`""` 为显式 `project`；非空具体名为 `profile`。未找到名称保留未解析绑定，禁止改作默认。 |
| `galtransl-default-backend-profile`、`galtransl-agent-default-backend-profile` | 分别导入 `defaults.translator`、`defaults.agent`。空表示没设置，不能自动选第一项。 |
| `galtransl-gendic-default-backend-profile`、`galtransl-subagent-default-backend-profile` | 导入 `defaults.gendic`、`defaults.subagent`；空分别继承正文、主 Agent。 |
| `galtransl-agent-session-backends`、`galtransl.extraction.modelBindings` | 迁移会话绑定和新会话草稿；空表示跟随主 Agent。历史 `profile_name` 仅在无新绑定时按名称解析，重名需人工确认。 |

插件端读取顺序：显式新版绑定 → 已导入的旧映射 → 该角色的未绑定规则。新版显式空值、失效引用不是“无记录”。导入在单一事务中写入版本、对照和绑定，取消或冲突不写。H07 只维护脱敏投影和普通偏好，**不得**把这些键的原始明文表写入偏好。

验收：先复现旧接口未定义路径与名称丢失问题；覆盖三态、四默认、两种会话、重名与重复迁移、密钥占位不覆盖、更新端点、凭据服务不可用、权限恢复和所有调用点。用不同模拟端点标记各角色，断言命中指定连接、非法引用零外发、假密钥不出现在 GUI/日志中。
