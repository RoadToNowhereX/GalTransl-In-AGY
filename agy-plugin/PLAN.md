# GalTransl Antigravity 插件实施计划

状态：待实施。基线为 `main` 的 `11dbd5d`。**首版交付目标是在 Antigravity App 内运行原版 GalTransl GUI**，包括新建项目、两套 Agent、全部项目页、模型设置、通用资源和应用设置。单独提供 MCP 工具、打开外部网页或拉起原桌面程序都不算 GUI 交付。

沿用 `desktop/src/` 的 React 组件、信息架构、配色、图标、交互和中英文资源。原桌面版和浏览器版继续共用这套源码。新增界面限于翻译方式选择、任务交接和宿主能力差异。下文的工具名、接口与文件拆分是实施约定，不表示已经实现。

| 阅读入口 | 对应内容 |
| --- | --- |
| [翻译方式](#mode) | 用户选择、全页与会话交接、两种翻译路径 |
| [宿主接入](#host) | 插件目录、React 构建、通信、持久化和 Tauri 替代 |
| [功能对照表](#gui) | 原页面、子模块、具体改动和逐项验收 |
| [任务协议](#jobs) | MCP 工具、批次校验、续翻和并发写入 |
| [实施与验收](#delivery) | 依赖顺序、实机验证、回归和发布条件 |

### 实施工单与契约

总计划管交付范围和验收，以下文件定义字段、时序和异常分支。JSON 是设计期可校验的输入，尚未接入运行时。优先级表示应在哪一阶段之前解决，并非删减首版范围。

| 阶段前置 | 详细设计 | 已确定的选择 |
| --- | --- | --- |
| 0、1 | [安装、目录、进程与更新](contracts/runtime.md) | 原生插件清单、Node 来源、离线资源、三个环境变量、私有数据、租约和升级顺序。 |
| 0、1 | [通信、写入与首屏启动](contracts/bridge.md) | 具名操作、模块求值顺序、存储门面、跨视图事件、YAML 与缓存版本冲突。 |
| 1 | [GUI 操作允许表](contracts/gui-operations.json) | 每项列明方法、模板、查询、请求体和权限；同路由按动作区分，互斥字段单独校验。 |
| 1、4 至 6 | [私有 HTTP、事件和文件](contracts/transport.md) | 私有握手与同进程认证、Python 事件缓冲、短轮询、快照恢复、上传封存和清理。 |
| 2 | [模型配置与旧数据](contracts/profiles.md) | 本机凭据窗口、未保存配置的测试与撤销、四种默认、会话绑定和三端兼容。 |
| 3 | [批次调度、编码和 Skill 步骤](contracts/translation.md) | 执行方式与模板分离，单批交接、逐项设置、可恢复提交、失败和跨会话接续。 |
| 3 | [批次 JSON Schema](contracts/batch.schema.json) | `next_batch` 与 `submit_batch` 双向结构；示例、字段间约束与重放规则见批次调度文档。 |
| 3、5 | [控制工具 JSON Schema](contracts/tools.schema.json) | 其余六个工具的双向结构和错误枚举；内置 Agent 的审批与宿主交接见翻译契约第 5 节。 |

<a id="mode"></a>

## 1. 用户决定谁来翻译

每次启动批量翻译时，用户从以下两种方式中选择一种。两种方式都必须在首版可用。

| 方式 | 谁生成译文 | 谁推进批次 | 需要的配置 |
| --- | --- | --- | --- |
| `antigravity` | 当前 Antigravity Agent 使用会话模型翻译 | Agent 主动调用 MCP 工具，逐批领取原文、提交译文 | 无需第三方 API Key |
| `api` | 用户指定的第三方模型 | GalTransl 后端调用 API，负责并发、重试和进度 | 本机模型配置名、翻译模板 |

- 用户可以直接说“用 Antigravity 试译 `chapter01.json` 前 20 句”，或“用第三方 API 的 `novel` 配置翻译剩余部分”。
- 原“开始翻译”页的启动按钮旁新增“翻译方式”分段选择器。新建向导可预选，启动前显示本次方式和范围；从聊天进入且未指定方式时，Skill 先让用户二选一。不能依据是否存在密钥替用户决定。
- `antigravity` 显示当前会话接管状态，不要求选择后端配置；`api` 显示原后端、模型、模板和配置入口。切换选项保留各自草稿，不覆盖原 API 模板偏好。
- 任务固定使用选定方式。限流、额度耗尽、认证失败、Agent 停止响应时都不得自动切换，尤其不能自动转入可能产生费用的第三方 API。
- 切换方式时先停止原任务，确认已保存的进度，再按用户选择新建任务。默认复用有效缓存，仅翻译尚未完成的内容；重翻已有译文需用户明确指定。

### 1.1 从 GUI 启动到 Agent 领取

| 入口 | 点击开始后的动作 | 用户看见的状态 |
| --- | --- | --- |
| 全页 `global`，Antigravity | 后端保存待接手的任务单，返回短期 `request_id`。展示可复制的“接手 GalTransl 任务 …”指令；用户在选定会话发送，Agent 调用 `start_translation(request_id)`。 | 先显示“等待会话接手”，提供复制、取消、重新生成。首次接手才建立翻译任务，未接手不占 worker。 |
| 会话侧栏 `aux_pane`，Antigravity | 创建同一类任务单。检测宿主 `message` 能力，用户点击后通过 `ui/message` 发送任务引用；不支持、拒绝或发送失败时保留手动交接。 | 发出消息不等于已开始。首次领取后显示已接手、当前批次及最后提交时间。 |
| 会话直接请求翻译 | Skill 核对项目、方式和范围后调用 `start_translation`。有待接手单时只用引用，禁止再次创建同一任务。 | GUI 通过共享任务列表定位同一 `job_id`，可查看或停止。 |
| 全页或侧栏，第三方 API | 用户确认配置后，经 GUI 专用操作直接提交后端任务，不需要打开会话。 | 立即显示排队或运行，刷新后继续跟踪。 |

任务单绑定已授权项目、配置文件、预处理模板、方式、范围和有效期，不包含原文或凭据。接手时复核权限和配置版本，禁止用附加参数改写范围。重复接手返回同一任务或明确冲突；取消、过期后不能启动。运行中换会话用 `继续 GalTransl 任务 job_id=…`，不重复创建任务。交接和后端重启分开处理，见[Skill 步骤](contracts/translation.md)。两种方式都复用同一任务详情和结果页。

### 1.2 原 GUI 中不同的模型入口

| 功能 | 模型选择规则 |
| --- | --- |
| 正文试译、批量翻译、连续重翻 | 使用本次选定方式。GUI、侧栏、聊天和原翻译 Agent 发起的正文任务统一经过方式校验。 |
| 原“翻译 Agent”“提取 Agent”对话 | 保留原 `AgentRunner`、会话、工具审批与模型配置。它们和宿主 Antigravity Agent 是不同会话；内置 Agent 请求使用宿主翻译时，同样需要交接。 |
| AI 翻译人名、生成 GPT 字典、子 Agent 校对 | 保留各自模型入口和默认值，启动前展示实际配置；正文选择 Antigravity 不会自动触发这些独立 API 任务。缺少配置时可跳过或手工编辑。 |
| 提取人名、检查问题、重建输出 | 沿用本地操作，不要求 API Key，也不唤起宿主模型。 |

<a id="host"></a>

## 2. 在 Antigravity 内挂载原界面

目标宿主是本机 Antigravity **App** 的 MCP Apps。完整界面注册为 `global`，同一资源另注册 `aux_pane` 供边聊边操作。CLI 和 IDE 不挂载该界面，仅保留可读的 MCP 文本结果，不能以此替代 App 实机验收。

阶段 0 对照 Google Antigravity Docs 的 **MCP Apps**、**Build plugins**，MCP Apps SDK 的 `App.getHostCapabilities()` 和 Rollup 的 `output.inlineDynamicImports` 说明，记录目标版本与实测结果。每视图 4 个并发是插件的保守调度预算，不把它或评估中的 24 当作已测宿主上限。宿主限制更低时按较小值调度，保留停止与审批优先级。`hideFloatingComposer` 按下文实测后决定是否保留。

### 2.1 目录与构建

| 位置 | 具体工作 |
| --- | --- |
| `agy-plugin/` | 放 `plugin.json`、`mcp_config.json`、`skills/galtransl/SKILL.md` 和本机 stdio 入口。通过 `${PLUGIN_ROOT}` 定位随包资源，`${PLUGIN_DATA}` 放插件运行信息。与 GalTransl 的 `plugins/` 分开。 |
| `desktop/src/main.tsx`、`app/App.tsx` | 抽出共用启动函数。新建 `main.agy.tsx`，禁止静态导入业务模块。安装存储门面、握手、预载后才允许 `i18n/core.ts` 和 `App` 求值，见[桥接契约第 3 节](contracts/bridge.md)。保留原 Provider 和路由树；验证 `HashRouter`，不能保留 hash 时只替换容器为 `MemoryRouter`。 |
| `desktop/vite.config.ts`、`desktop/package.json` | 增加独立 `build:agy` 目标，引导和业务分开构建，内联 JS、CSS、图标和供应商图片。实测发布版模块求值顺序。单文件 HTML 以小于 10 MiB 为构建门槛，离线可启动，不引用开发服务器或绝对资源路径。超限先压缩资源和移除未引用依赖，不删页面。 |
| `agy-plugin/` 的 MCP 服务 | `galtransl` 插件的服务键为 `workbench`。`open_galtransl` 声明 `_meta.ui.resourceUri = ui://galtransl/workbench.html` 和 `_meta["com.google.antigravity/ui"].entrypoints` 的两个入口。通过 `resources/read` 返回 `text/html;profile=mcp-app`，工具只返回文本和定位数据。手动打开的 `{}` 参数进首页或上次位置，重复定位不冲掉草稿。 |
| `build/agy-plugin/` | 按[发布树和环境矩阵](contracts/runtime.md)组装，区分宿主 Skill 与提取 Skill。开发时可用仓库解释器；发布包不依赖仓库、系统 Python、Vite 或 Tauri 窗口。只提交源码、契约及构建脚本。 |

阶段 0 先试验以下入口声明。`hideFloatingComposer` 是候选扩展，不作为布局依赖。应在普通及最大化侧栏检查 `AgentPage`、`ExtractionPage` 输入区和 `ProjectTranslatePage` 启停按钮。若字段被拒绝则移除，若无效则按宿主安全区和实测遮挡高度预留底部空间，验证 420×800 下仍能滚动至最后一项。

```json
{"entrypoints":[{"type":"global","title":"GalTransl"},{"type":"aux_pane","title":"GalTransl","hideFloatingComposer":true}]}
```

```text
原 React GUI -> MCP Apps 桥接 -> GUI 专用操作 ┐
Antigravity Agent -> MCP 批量翻译工具         ┘-> 同一本机插件后端
原桌面端 / 浏览器 -> 原有 HTTP 传输 -> 独立后端实例，共享 Python 代码
    antigravity: Agent 领取一批 -> 会话内翻译 -> 提交 -> 后端校验并保存 -> 下一批
    api:         Agent 启动任务 -> 后端调用第三方 API -> Agent 按需查询或停止
    共同出口:    译后处理 -> 问题检测 -> 完整缓存快照 -> 文件插件写入 gt_output
```

- `mcp_config.json` 用 `command: "node"` 和 `${PLUGIN_ROOT}/scripts/mcp-server.mjs` 启动 stdio 服务，标准输出只写协议消息。阶段 0 实测 App 在未装系统 Node 时的回退。用 `--agy-private --host 127.0.0.1 --port 0 --ready-file` 启动 Python 后端。全页、侧栏和会话复用同一插件后端；通过[租约](contracts/runtime.md)回收，不依赖视图退出回调，不能接管桌面端进程。
- MCP 服务把界面操作与模型工具分开。GUI 以 `@modelcontextprotocol/ext-apps` 调用具名操作，服务侧映射到允许的 API 和参数；模型只拿到第 4 节的受限工具。无 UI 能力的客户端不注册 GUI 操作，不能仅依靠 `visibility: ["app"]` 隔离权限。服务侧复核项目、会话、写权限和目录，不提供任意 URL、命令或文件写入代理。
- 复用 `GalTransl/server.py` 的 `JobRegistry` 和 `GalTransl/Service.py` 的任务执行流程。当前互斥只在单个后端进程内生效；插件和桌面端可能各自启动后端，需在共同写入路径补充跨进程项目互斥。
- 两种方式共用 `GalTransl/Frontend/LLMTranslate.py` 的切分、缓存命中、字典、前后处理和文件输出，沿用 `config.yaml`、`gt_input`、`transl_cache`、`gt_output`。运行时资源和用户数据路径统一走 `RuntimePaths`。

### 2.2 数据通道和状态恢复

先实现 `desktop/src/lib/host/` 下的桌面、浏览器、Antigravity 三个适配器。保留 `lib/api.ts` 和 `pages/extraction/api.ts` 作为业务调用入口，内部请求逐处迁移为具名操作，单独覆盖图片、流式和旧存储调用点。现有业务页面不得直接依赖 MCP SDK、拼接本机端口或检查 Tauri 全局变量。

| 编号 | 现有依赖 | 插件实现与验收 |
| --- | --- | --- |
| H01 | `apiRequest`、`extractionApi` 和 `ConnectionContext` | 按[具名操作清单](contracts/gui-operations.json)和[桥接契约](contracts/bridge.md)改造每个请求，统一还原错误和取消；禁止未知操作、任意 URL 和 iframe 跨域直连，不放宽提取来源校验。桌面和浏览器保留原 HTTP 签名。 |
| H02 | 首页、侧栏、翻译页、Agent 卡片分别轮询 | 同一视图复用任务快照，按项目、会话去重。每视图最多 4 个并发调用，后台查询最多占 3 个，给停止、审批留位置。隐藏时停非关键轮询，重新可见先取快照；全页和侧栏同时打开不能重复启动任务。 |
| H03 | `subscribeAgentStream`、`agent/useAgentStream.ts` | Python 订阅原事件源，GUI 按[事件游标](contracts/transport.md)短轮询。保留合并、结束帧和历史回放；缺口先补 `status/transcript`，按 `after_step` 重建订阅，旧会话迟到事件不能串入新会话。 |
| H04 | `extraction/useExtraction.ts` 的 `EventSource` | 插件使用统一事件页，重建时以 `session_id` 和 `after` 接续提取流，以 `before_seq` 拉旧消息，保留审批、队列、工具和工作区刷新顺序。同一待答请求只能处理一次。 |
| H05 | `ProjectNamePage.tsx` 的 POST 流式读取 | 把请求、解码和取消下沉到 `lib/api.ts`。Python 持有流标识和人名快照；关闭时传递取消，缺页用 `names.snapshot` 恢复，不能重发付费任务或误报整表成功。 |
| H06 | 大缓存、搜索、图片、背景和工具结果 | 存入会话的工具结果控制在 1 MiB 内，只传摘要和引用。GUI 专用读取按字节预算分页；大文件编辑传变更集和版本号，后端合并后走原保存逻辑。图片按块读取及上传，预览释放对象 URL。用超过 1 MiB 的夹具验证首尾、搜索和保存不截断。 |
| H07 | `projectStorage.ts`、`storedPreference.ts` 及散落的 `localStorage` | 改用显式存储门面，预载含 `galtransl-open-projects`、`galtransl-config-file` 的普通偏好，版本变化在各 iframe 补发原 `CustomEvent`。模型、凭据不进偏好。原项目可选目录打开，桌面会话及全局数据显式导入。 |
| H08 | `CachedRoutes`、`PageActivity`、未保存编辑 | 隐藏视图可能随时被回收，不依赖固定数量或关闭回调。配置、字典、缓存和向导草稿按项目及文件独立暂存，恢复前核对磁盘版本；草稿不直接覆盖正式文件。敏感字段和临时图片不写草稿。 |

### 2.3 原生能力逐项替代

对照 `desktop/src-tauri/src/main.rs` 注册的 9 个命令及对话框、拖放、通知、外链、窗口插件。桌面适配器继续调用原命令；下表为 Antigravity 实现。

| 编号 | 原有操作 | 落实方式与不可用时的交互 |
| --- | --- | --- |
| N01 | `ensure_backend_ready`、窗口标题、`set_backend_console_preference` | 用插件握手返回版本、连接状态和实例标识。标题在宿主页签和应用内显示；后台无控制台时展示实际托管状态，提供脱敏诊断，不能显示无效的 Tauri 开关。 |
| N02 | 选择配置、父目录、游戏、工作区、Skill 和解释器 | 新增共用选择器，支持授权目录树、文件过滤、手输路径校验及取消。初次越出授权根需由本机用户选择并确认；不从浏览器文件名推断绝对路径。授权区分项目、只读游戏和可写工作区。 |
| N03 | `create_dir`、`write_text_file`、`copy_files` | 收敛为后端“创建项目”“导入输入文件”操作。检查名称、路径与现有配置，初始化三目录和配置；拖放可读文件按块导入。重名提示、去重，失败报告逐项结果，禁止向 Agent 提供任意路径写入工具。 |
| N04 | `open_folder`、`reveal_file`、目录拖放 | `Sidebar`、`FolderContextMenu`、字典、文本和工作区共用路径操作。本机按项目和相对路径定位，优先打开或选中文件；不可用时显示内置目录浏览和复制路径。目录拖放拿不到可信路径时转入 N02，保留已选项目。 |
| N05 | `read_image_file`、粘贴和拖图 | `agent/images.tsx` 保留压缩、预览、移除和会话隔离；使用浏览器文件对象或授权文件读取。游戏目录拖放与输入框图片拖放不相互抢事件。 |
| N06 | `externalLink.ts`、`desktopNotify.ts`、剪贴板和确认框 | 经宿主打开外链，失败提供可复制地址；审批、提问及完成提醒优先用可用通知，否则保留原未读标识和站内提示。复制失败显示可选中文本；将 `window.confirm` 改为 `AnimatedDialog`，测试焦点恢复、Esc 和保存快捷键。 |
| N07 | `install_application_update` | 保留版本检查、稍后提醒、忽略和下载。按[升级顺序](contracts/runtime.md)先停任务、后端和 stdio 再替换，刷新服务并核对插件、后端及提取 Skill 版本；不运行桌面安装器。验收 Windows 锁占用与用户数据保留。 |

<a id="gui"></a>

## 3. 原 GUI 功能对照表

对照 `app/App.tsx` 的 10 个路由入口、`components/ProjectLayout.tsx` 的 5 个项目页签和各页实际挂载的弹窗。下表文件名相对 `desktop/src/`，省略 `.tsx`。**直用**指共用原组件和交互，仅通过第 2 节适配公共依赖；**改接**指保留原页面，修改指定数据或操作；**新增**只补原版没有的能力。每行最后一列都是独立验收项。

### 3.1 应用框架、首页与项目创建

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| G01 启动与连接 | 改接 `features/connection/` 的 `BootstrapGate`、`StartupSplash`、`ConnectionContext`、`ConnectionStatusCard`。以 H01、N01 获取模板、版本和连接状态，保留错误边界与重新连接。 | 冷启动、超时、后端退出后重试均能进原首页，故障时可诊断。 |
| G02 导航与页面缓存 | 直用 `App`、`CachedRoutes`、`PageActivity`、`ProjectLayout`、`projectTabMemory`。改接 `Sidebar` 的多项目拖排、折叠、关闭当前/其他/全部、右键菜单、运行与未读提示。 | 两项目切换恢复各自页签和配置文件；关闭有草稿的项目有提示，切页不重启任务。 |
| G03 视觉与布局 | 直用 `styles/`、`Icon`、`CustomSelect`、`AnimatedDialog`、`UiMotion`、页面状态组件和 Portal。插件样式限定在宿主根元素；全页保持原布局，窄侧栏将导航、文件列表和工作区改为可切换抽屉。 | 全页和窄侧栏的主按钮、菜单、弹窗、拖动分隔条均可触达，长路径和英文不遮挡。 |
| G04 首页 `/` | 改接 `HomePage`、`GettingStarted`、`HomeTranslationFlow`。保留版本、项目链接、快速上手、最近项目、移除记录、统计和流程提示；无 API 配置也能走宿主翻译路径。 | 通过 N02 打开非默认 YAML 文件，重新打开仍选中该配置；移除历史不删除磁盘项目。 |
| G05 全局任务 | 直用 `HomePage` 实际任务列表和历史合并逻辑，接 H02、H07。按任务 ID 停止，清空只作用于已结束任务，恢复时校正失联任务。 | 首页、侧栏、项目页和 Agent 卡片状态一致，历史保留数量生效。 |
| G06 新建 `/new-project`：位置与文件 | 改接 `NewProjectWizard` 前两步和 `lib/newProjectWizard.ts`，使用 N02、N03。保留上次父目录、已有 `gt_input`、拖放多文件、格式兼容提示及文件插件推荐。 | 新建、继续已有目录、重复导入、取消和失败重试均不覆盖已有 `config.yaml`。 |
| G07 新建：后端与人名 | 改接向导后两步。保留文件插件设置、并发、固定/动态句数、目标语言、规范、`dump-name` 结果和后续指引。加入方式预选；保留“打开项目”“进入翻译 Agent”及提取交接。 | 无 API Key 可完成向导；返回上一步不清空输入，提取失败可重试，完成后只登记一次项目。 |

### 3.2 模型与应用设置

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| S01 模型设置 `/backend-profiles` | 新增[配置与绑定服务](contracts/profiles.md)，替换失效的 `_BACKEND_PROFILES_PATH` 读写。复用 `BackendProfilesPage` 的供应商预设、自定义、创建、复制、重命名、编辑、删除，接稳定 ID、项目三态、四种默认和会话绑定。 | 旧数据显式导入；改名不破坏引用，删除冲突有提示，缺失配置零模型请求。 |
| S02 连接和代理 | 新增后端连接解析和配置快照；改接 `BackendConfigEditor`、`ProxyConfigEditor`、`ProviderLogo`、`modelProviders.ts`。保留多令牌、协议、模型列表、轮询/降级、流式、思考等级、上下文、可用性、超时、RPM、退避、Sakura 多端点及代理认证。 | 测试每个任务入口的配置优先级；用本机模拟接口拉取模型、测试、保存和重开，变更端点不泄露旧凭据。 |
| S03 凭据与登录 | 新增本机凭据保管、受保护录入、凭据引用与脱敏投影；复用 `CodexLogin` 和原登录、取消、回调、状态与退出。项目 YAML 与代理密码同样执行保留、显式替换、确认清空三种语义。 | 掩码不覆盖原密钥；假凭据不出现在 MCP、预览、聊天、日志、偏好中。取消授权后可重试。 |
| S04 外观 `/settings` | 直用 `SettingsPage` 外观分区、`i18n/`、主题变量和 `lib/motion.ts`。接 H06、H07、N01：语言、浅色/深色/系统、配色、禁用动画、背景上传/清除、背景和容器透明度、文本字号、首页记录数量。 | 热切换中英文和主题不清草稿；关闭重开仍生效，清除背景后不复现。 |
| S05 提示词 `/settings/prompt-templates` | 直用 `PromptTemplatesPage` 的独立与嵌入入口。保存、重置 System/User 覆盖及占位符说明接 H07；API 任务读取同一份覆盖，宿主模式只传适用规范，不把 API 工具协议强加给会话。 | 修改、切换和重置模板后，对应 API 请求内容正确，其他模板保持不变。 |
| S06 通用规范 `/settings/common-guidelines` | 直用 `CommonGuidelinesPage`、`/api/translation-guidelines`，保留文件列表、创建、编辑、重读、保存、删除、快捷键和默认规范保护；确认框走 N06。 | 两个入口看到同一版本，新建后向导可选；默认规范不可删除。 |
| S07 插件清单 | 直用 `SettingsPage` 实际嵌入的 `PluginListSection`，列出文件、文本、问题三类，显示版本、作者、模块和设置摘要；配置编辑走 `PluginSettingsEditor`。不挂载未接路由的旧 `PluginsPage`。 | 数量与 `/api/plugins` 一致，内置插件文案按 `plugin-map.json` 翻译，第三方元数据原样回退。 |
| S08 高级、关于与更新 | 改接 `RequestRecordSection`、`ConnectionStatusCard`、`features/update/UpdateNotice`。保留录制关闭/仅成功/全部、版本与作者、连接诊断、检查更新及说明；按 N07 处理安装。 | 模拟离线、发现更新、忽略和恢复连接；录制模式持久化且不记录凭据，插件不调用桌面安装器。 |

### 3.3 开始翻译与构建输出

项目路由统一为 `/project/:projectId/*`。沿用 `ProjectPageContext` 的目录、项目标识和实际配置文件名；授权校验在后端完成，不能把编码后的目录当作权限凭证。

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| T01 `translate` 启动区 | 改接 `ProjectTranslatePage`、`useProjectTranslationConfig.ts` 和 `backendUsage.ts`。新增第 1 节方式选择与交接状态，复用原模板、后端选择、启动动画和停止按钮。普通翻译、GenDic、提取人名、重建分别处理。 | 两种方式都有可用启动路径；执行中锁定方式、范围和配置，辅助任务不改变上次正文模板。 |
| T02 试译与选区 | 新增范围面板，调用项目 `files` 获取输入列表和句数，提供全部、指定文件、每文件句子区间，提交前显示实际文件数及范围。聊天与 GUI 使用同一 `TranslationScope` 校验。 | 选两个文件各前 20 句，只处理目标范围；空选择、反向区间和越界不能意外启动全量。 |
| T03 运行监控 | 直用 `translateRuntimeShared`、`tokenUsage.ts`、`useSuccessTail.ts`，映射任务和项目 `runtime`。保留总进度、交叉句、速度、ETA、用时、工作线程、Token 明细、阶段和文件活动。 | API 统计与后端一致；宿主未提供的 Token、思考和并发数据标为不可用，不编造为零；等待接手与运行可区分。 |
| T04 最近译文和错误 | 直用最近译文列表、文件进度环和筛选、失败数、错误详情、复制、重翻词条及跳转。将批次校验错误归到相应文件和句子，保留失败原因与重试状态。 | 筛选多个文件再清除不会跳行；可从错误找到原句，从重翻词条跳到对应配置。 |
| T05 连续重翻 | 改接页面当前的自动重翻 `useEffect`。插件版将调度放到共享后端，按项目和前一任务 ID 去重，保留“连续三轮未减少即停止”。沿用原方式和范围，Agent 模式由同一会话继续领取，不自动切 API。 | 全页、侧栏和任务预览同时打开只触发一次；关闭视图不重复提交。用户停止、无剩余或达到停滞阈值后不再启动。 |
| T06 构建输出 | 改接 `Sidebar` 的 `rebuilda`、结果提示和 N04，保留 `rebuildr` 仅重建结果的后端语义。走原 `RebuildTranslate.py`，未命中时报告缺失文件和句子，不自动补译。 | 翻译中禁止重建；成功可查看 `gt_output`；缺缓存显示原因，重建不调用模型。 |

### 3.4 浏览文本、搜索与问题处理

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| C01 `cache` 文件与条目 | 改接 `ProjectCachePage` 的文件列表、多选、目录定位和刷新。直用 `CacheEntryCard`、`cacheEntries.ts`、`virtualList.ts`；接 H06 保持跨页索引和滚动锚点。 | 有缓存与 `uncached_files` 同屏；未翻译文件回落原文且只读，首次翻译后自动转为可编辑，不重复列出。 |
| C02 编辑与保存 | 直用原始/送翻原文、预译、校对、终译预览、说话人、控制字符与跳过检查。保留单条删除/恢复、撤销未保存更改、单文件/全部保存、批删文件及确认。新增[版本化变更集和项目占用检查](contracts/bridge.md)，复用原问题重算。 | 两文件分别编辑后保存其一，另一草稿仍在；版本冲突返回 409，占用返回 423，不强制覆盖。 |
| C03 搜索替换 | 直用 `CacheSearchConditionRow`、`SearchResultCard` 和 `GalTransl/Search.py`。保留文件内查找、跨文件多条件、字段选择、正则、未翻译原文、问题筛选、命中高亮、跳转、替换预览和执行。 | 相同条件的 GUI 和后端结果、数量一致；预览后内容变化需重新预览，取消不写入。 |
| C04 问题页签 | 直用问题分类、数量、按类型定位和只看问题句；接 `problems`、`problem_filter_stats`，保留加入问题过滤、重翻关键字以及编辑正则。 | 修改过滤或重翻设置后，列表、条目标记、配置页和翻译页计数同步刷新。 |
| C05 词典命中 | 直用 `useCacheDictionaryMatches`、`CacheDictionaryPill/Details/Table`。对可见范围批量查译前/GPT/译后词典命中，详情保留文件、行号、分页和重试。 | 快速滚动、换文件或改字典后不显示过期结果；覆盖新旧缓存字段。 |

### 3.5 配置编辑的九个分区

`config` 复用 `ProjectConfigPage`、`project-config/ConfigSectionNav`、`ConfigFieldRow`、`KeyListEditor`。保留当前分区、脏状态、保存、错误反馈和 **只读 YAML 预览**。新增[字段补丁与版本检查](contracts/bridge.md)，与预览共用合并器；保留未知字段、原凭据和旧插件配置，预览先脱敏。按数据语义验收，不承诺 YAML 注释或排版原样保留。

| 编号 / 组件 | 复用与实施 | 验收 |
| --- | --- | --- |
| P01 `FileIOSettingsSection` | 直用文件插件、自动识别、分割方式/数量/交叉句、换行、保存间隔和日志选项；复用 `PluginSettingsEditor`。 | 分割设置更改后可复用旧分片缓存，插件字段往返不丢失。 |
| P02 `TranslationSettingsSection` | 复用语言、排序、规范、并发、固定/动态批量、尾段拆分、多轮上下文、时间、跳过、重试和模型参数。按[生效矩阵](contracts/translation.md)显示运行值，宿主模式单 worker、无尾拆或自适应，不改 YAML。 | 接手批次按目标语言、规范和句数生成；切回 API 后原参数仍在。 |
| P03 `BackendSettingsSection` | 改接 S01 至 S03，保留跟随全局、指定配置、使用项目自身配置、在线接口、Sakura、代理和自动调节并发。 | 能辨别三个配置来源；宿主翻译不检查 API 连通性，模型选择不写错项目。 |
| P04 `TextProcessingSettingsSection` | 直用文本插件启停和 YAML `SettingsSchema` 动态设置，后端沿用 `legacy_path`。 | 旧项目加载后可直接编辑，译前和译后插件按配置生效。 |
| P05 `DictionarySettingsSection` | 直用通用目录、三类字典文件清单、排序和作用于姓名字段的开关，目录接 N02。 | 保存后字典管理、姓名页和翻译任务读到同一配置。 |
| P06 `ProblemAnalyzeSection` | 直用问题插件及检测项、来源、默认值恢复和插件设置，后端合并去重。 | 停用来源插件有提示，旧项目未知项不被无故删除。 |
| P07 `RetranslKeySection` | 直用关键字增删及关联过滤条件，与 C04、T04 共用配置读写。 | 从问题页添加后立即可见，下一次指定重翻按当前规则命中。 |
| P08 `ProblemFilterSection` | 直用过滤正则、白名单和统计，保留按文件与条目恢复。 | 错误正则能修正；不同文件中序号相同的句子不串用白名单。 |
| P09 `ProjectGuidelineSection` | 直用项目规范的首次创建、编辑、重读、保存和快捷键；区分 S06 通用规范与项目文件。 | 只修改本项目；两种方式均使用后端解析后的有效规范。 |

### 3.6 项目字典、通用字典和人名

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| D01 `dictionary` 与 `/common-dictionaries` | 直用 `ProjectDictionaryPage`、`CommonDictionaryPage` 和共用 `DictionaryManager`。分别映射项目与通用 API，保留译前/GPT/译后分组、文件新建/删除/刷新、定位和侧栏宽度。 | 同名项目字典和通用字典不会写错；刷新外部修改时保护未保存内容。 |
| D02 字典条目 | 直用卡片/纯文本切换、分段和类目筛选、普通/条件/场景/GPT 条目、注释空行、增删、拖排、查找、快捷保存及跳转文本搜索。 | 来回切换编辑方式保留原有格式，拖排后保存并重开顺序一致。 |
| D03 AI 生成 GPT 字典 | 改接 `ProjectDictionaryPage`、`DictionaryManager`、`backendUsage.ts`。确认实际 GenDic 专属或继承的配置，再提交 `GenDic`，沿用 `GalTransl/Backend/GenDic.py` 的增量结果。 | 专属配置优先；工作台显示阶段/条目，停止后能看到已保存、新增和重复数量，不占用正文方式。 |
| D04 `names` 人名表 | 直用 `ProjectNamePage` 的提取、来源/次数、搜索、增删、整列粘贴、GPT 字典用于人名、延时自动保存与立即保存。 | 保留脚本变量和手工修改；离开再返回表格与磁盘一致，切换字典开关同步 P05。 |
| D05 AI 翻译人名 | 改接模型选择弹层和 H05；仅处理未填译名，显示进度、取消与错误。 | 已填译名不覆盖，取消后保留已完成项，重新启动只处理剩余项。 |

### 3.7 原翻译 Agent 和两套 Agent 的共用组件

保留 `/agent` 的 `AgentPage`、`pages/agent/` 与后端 `GalTransl/Agent/`。原 Agent 的聊天、审批和记忆继续留在 GalTransl 内。用户通过 Antigravity 会话领取的是第 1 节的正文任务，不把原应用会话、工具参数或整份历史同步给宿主模型。

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| A01 项目与会话 | 改接 `AgentSessionSidebar`、`agent/storage.ts`、`agentActivity.ts`。保留项目分组、选择/新建项目、展开与更多、创建/切换/重置/删除会话、关闭分组和未读状态，后端 JSONL 仍是历史来源。 | 旧会话重启可回放；运行中的会话不能误删；两个项目草稿和未读状态独立。 |
| A02 输入与模型 | 直用 `composer`、`ComposerSelect`、`QuickCommands` 和 `drafts.ts`，接 N05 图片。改接 `getAgentTranslatorBackendContext`，分别传主 Agent、子 Agent、正文、GenDic 的配置引用，显示实际绑定和上下文用量。 | 文本、图片、快捷指令、插话、停止均可用；切会话恢复草稿，主 Agent 绑定不会覆盖正文方式。 |
| A03 队列与中断 | 两页共用 `MessageQueue`，分别映射 `/api/agent/queue/*` 和 `/api/extraction/queue-*`。保留编辑、删除、立即发送、停止后继续及失败恢复。 | 排队中切页再返回内容不丢；立即发送只打断目标会话，不重复发送。 |
| A04 时间线与工具 | 直用 `AgentGroupView`、`ReadToolGroup`、`ToolRow`、`Markdown`、`MessageCopyButton`、`timeline.ts` 和 `toolMeta.ts`。接 H03、H04 展示历史、流式增量、思考/重试、工具参数/结果、折叠、复制、错误及滚动跟随。 | 历史和实时事件接合不重复；用户上滚不被抢回底部，切回最新可跟随，长工具输出可展开。 |
| A05 审批与提问 | 直用 `PermissionCard`、`AskUserCard`、`permissionMode.ts`，保留四档权限、变更预览、允许一次/会话允许、拒绝原因、多题、跳过和自填。分流到各自原审批接口，不能让模型工具代替用户审批。 | 待审批时重开 GUI 仍能答复；切换权限后原授权按既有规则失效，重复点击不重复执行。 |
| A06 子 Agent 校对 | 直用 `SubagentList` 和工具详情，保留并发进度、重试、报告、校对意见、实际修改、未验证与失败数。仍由原 `AgentRunner` 调度，使用子 Agent 配置。 | 模拟部分失败、停止和重试，汇总与明细一致，可定位需复核的句子。 |
| A07 任务与引用预览 | 直用 `TranslationJobCard`、`AgentCacheRef` 和 `ProjectTranslationPreview`，在原弹层内打开翻译、文本、项目/通用字典，保留跳转和缓存失效通知。接 T05 的单一调度。 | 从聊天打开文件指定行、改词典、回文本查词再关闭，能回原会话滚动位置；预览不重复启动任务。 |
| A08 编辑历史与撤销 | 直用 `CacheEditSummary`、`CacheHistory.py` 和 `CacheHistoryHttp.py`。按会话与轮次分页查历史、查看逐文件差异、撤销及冲突提示；修改后通知 C02、A07 刷新。 | 可撤销一轮跨文件编辑；遇到后续人工修改时整次拒绝并列出冲突。 |
| A09 上下文与记忆 | 两页直用 `AgentSettings`、`MemoryManager`、`ContextMeter`，保留 `billion-context` 压缩状态、检索和还原，以及 `agent-mnemon` 全局/项目记忆、常驻/按需、增删改查。 | 两个 Agent 开关独立，全局记忆按原规则共享，项目记忆隔离；关闭功能后旧历史仍可读。 |

### 3.8 提取 Agent 与项目交接

保留 `/extraction` 的 `ExtractionPage`、`pages/extraction/`、`GalTransl/Extraction/http.py` 及原执行环境。复用原提取工具和审批，不把 `bash`、`run_python` 或文件写入直接注册为宿主 MCP 工具，也不修改上游 Skill。

| 编号 / 功能 | 复用与实施 | 验收 |
| --- | --- | --- |
| E01 环境设置 | 改接 `Dialogs` 的 `EnvironmentDialog` 和原环境 API。保留 Skill 目录、版本探测、检查/下载/更新、自动更新、应用 Python/系统 Python 探测与自定义路径。按原打包规则提供内置解释器和 Windows BusyBox。 | 缺少必需 Skill 时入口有引导并禁止发送；模拟安装、切换解释器、检查失败和重试均正确。 |
| E02 新建与会话文件夹 | 改接 `CreateDialog`、`SessionFolders`、`useDirectoryDrop`，通过 N02、N04 分别选择游戏和输出目录。保留按游戏分组、新建、跳转已有会话、关闭组、删除及运行保护。 | 已打开游戏再次拖入能定位原会话；选择已有工作区不清空文件，取消不新建。 |
| E03 提取对话 | 直用 `Composer`、`Conversation`、`useModelProfile`、`useExtraction`、`transcript.ts`，接 H04、A02 至 A05、A09。保留提取/检查/回填快捷指令、历史上翻、工具输出、提问和权限预览。 | 旧提取会话能接续；断线后可继续审批、回答、修改队列和停止；两套 Agent 的同名会话互不串流。 |
| E04 工作区 | 改接 `Workspace` 的 `files`、`preview`、刷新、分页、目录返回、预览展开和打开文件夹；保持工作区开关与会话绑定。 | 工具完成后文件树刷新；大文件可继续读取，切换会话时旧预览不闪回，越界访问被拒绝。 |
| E05 转为翻译项目 | 直用 `NewProjectWizardRef`、`lib/newProjectWizard.ts` 和 `/api/extraction/import`。保留 `@new_project_wizard(...)` 渲染、工作区导入、已有配置直接打开、无配置预填向导及创建后进入翻译 Agent。 | 用临时 `gt_input` 走完整交接，项目不重复创建；从翻译页生成 `gt_output` 后能回原提取会话继续回填。 |

### 3.9 跨模块联动

- **同一项目只有一份状态。** 以项目标识、配置名、任务或会话 ID 为键。配置保存同步向导、翻译和 Agent；字典变更刷新命中和姓名；缓存保存/撤销刷新问题、进度和引用。全页与侧栏通过后端版本号同步，不依赖跨 iframe 的浏览器事件。
- **原组件只有一个实现。** `SettingsPage` 嵌入的规范/提示词与独立路由、`ProjectTranslationPreview` 与项目页、两套 Agent 的公共卡片共享组件和适配器。旧 `features/jobs/JobSubmitForm`、`JobList` 等未挂载界面不另建入口，按当前首页和工作台验收。
- **同一次业务操作只执行一次。** 新建、任务启动、队列立即发送、审批与保存带操作标识。若关闭视图导致调用中断，重新打开先查结果，不自动重发有副作用的请求。写入失败保留用户输入和重试入口。

<a id="jobs"></a>

## 4. MCP 工具与调用顺序

`mode` 表示译文来源，`translator` 表示 GalTransl 翻译模板。下表是摘要；必填项、互斥和回执以[控制工具 Schema](contracts/tools.schema.json)及[批次 Schema](contracts/batch.schema.json)为准。

| 工具 | 输入与结果 |
| --- | --- |
| `open_galtransl` | 打开或定位原工作台。无 UI 客户端返回文本说明；不自动启动任何翻译。 |
| `inspect_project` | 检查已授权项目、文件、进度和可用 API 配置摘要，返回项目标识，不发起模型请求。 |
| `start_translation` | 二选一：只传 `request_id` 接手；或用 `operation_id`、项目与配置版本、方式、模板、`scope` 新建。API 还需绑定和对应版本。返回 `job_id`、实际方式、范围、状态和重放标志。 |
| `next_batch` | 仅限 `antigravity`。按 `job_id` 返回待译批次、暂未就绪或任务终态。 |
| `submit_batch` | 仅限 `antigravity`。提交 `job_id`、`batch_id` 和逐句译文，返回已保存数量或可修正的错误。 |
| `translation_status` | 返回已命中、已保存、待译、失败数量、最近确认批次及下一步操作。宿主消费者用 `release:true` 和 `operation_id` 释放自己的领取权。 |
| `stop_translation` | 用 `operation_id` 去重，校验项目当前任务与 `job_id` 一致后停止，释放等待中的批次，保留已保存结果。 |
| `inspect_result` | 按文件查看问题摘要、输出路径和抽样译文，避免返回整部文本。 |

范围沿用 `GalTransl/TranslationScope.py`：指定文件后，`0-20` 表示每个文件按解析顺序取前 20 句。试译不修改范围外已有译文。启动时必须区分“用户选择全部”和“指定文件列表无效”，避免意外启动全项目翻译。

### 4.1 Antigravity 模式

1. 用 `JobSpec.mode` 在插件内部选择批次交接实现，不新增全局模板。保留原 `select_translator`，确保 Gal、Novel、自动分流与跨模式缓存判定一致。宿主任务不初始化第三方模型客户端、不调用 `agy -p`、不反向请求模型。
2. 按[调度与编码契约](contracts/translation.md)串行发放未命中句，分离只读上下文。Agent 主动调用 `next_batch` → 翻译 → `submit_batch`，输入和结果均按[Schema](contracts/batch.schema.json)校验。
3. 提交先做整批结构校验，错误最多修正两次。保存确认后才推进；问题插件在文件收尾标记问题，不自动打回同一批。中断、限流、拒绝和上下文交接依照 Skill 步骤处理。
4. 只有输出写入成功才报告完成。会话结束后不会自行生成译文；新会话凭已授权的 `job_id` 接续，后端重启则根据摘要和缓存重新建任务。

### 4.2 第三方 API 模式

1. 用户在 S01 至 S03 配置供应商、模型、接口协议、端点和凭据。按[角色引用表](contracts/profiles.md)在后端解析 `profile_id`、默认或项目自身配置，锁定本次快照。凭据不进入对话、MCP 参数或任务日志。
2. 复用 `POST /api/jobs`、现有翻译模板及 `GalTransl/ModelAPI.py` 支持的协议。默认模板可用 `auto-translate`，仅在用户选定的 API 配置内执行；配置不存在或无效时直接报错，不回退到其他模型配置。
3. 后端独立推进翻译，Agent 只需查询进度、停止或查看结果。此模式拒绝 `next_batch` 和 `submit_batch`，不将整批原文送回 Antigravity 代译。

### 4.3 断点续翻与数据一致性

- 在后端为批次领取和提交新增专用接口。现有 `/cache/save` 面向已存在的缓存文件，不能承担首次翻译。新任务通过 `GalTransl/Cache.py` 的增量日志和文件完成时的快照写入。现有写入遇到文件占用可能只记警告并跳过；增加可核实的写入结果，未持久化不能确认该批成功、递增进度或发放下一批。
- 重复领取返回同一未提交批次。提交成功但响应丢失时，相同批次、相同内容返回原回执；内容冲突、任务已停止或批次已失效时拒绝写入。不要用原文文本作为唯一标识。
- 停止或等待超时要唤醒正在等待译文的 worker，释放项目占用。后端重启后用新任务重新计算缓存命中，未确认的批次重新领取，不依赖旧会话历史或内存中的 `job_id`。
- 保留已有译文来源，新增译文记录实际来源。不能获知 Antigravity 具体模型时只标记 `Antigravity Agent`。沿用现有问题检测与输出路径，不要求旧项目迁移缓存。

### 4.4 GUI 专用操作与现有接口的分界

下表是索引，[允许表](contracts/gui-operations.json)和[校验规则](contracts/bridge.md)是执行依据。服务端检查客户端扩展并以 `visibility: ["app"]` 注册 GUI 工具；iframe 连接后调用 `app.getHostCapabilities()`。两层检查分开，私有方法须处理 `-32601`；无 GUI 能力时不提供编辑、授权和审批操作。

| 分组 | 复用 | 需要新增或改接 |
| --- | --- | --- |
| 启动与存储 | `version`、`translators`、`app-settings`、`custom-background` | 视图偏好加载、按版本写入、草稿恢复、界面能力清单；大图片分块。 |
| 项目与设置 | `projects/:id` 的配置、文件、规范、进度、字典、姓名、问题；全局 `plugins`、`prompt-templates`、`translation-guidelines` | 授权根、创建及导入；新建模型与绑定服务。配置读和 `config/preview` 脱敏，新增字段合并写入、凭据保护、文件版本检查和跨进程占用锁。 |
| 任务 | `jobs`、`jobs/:id`、项目 `runtime`、`stop`、`logs` | 待接手单创建/取消/查询、按任务 ID 条件停止、批次队列及回执、连续重翻去重。`JobStatus` 保持原五种状态，等待接手属于任务单，运行中的等待领取属于任务阶段。 |
| 文本与结果 | `cache`、`cache/search`、`cache/replace`、`cache/history`、`cache/dictionary-matches`、`cache-output` | 大文件按版本和区间读取、条目变更集提交、版本冲突返回。查询和写入沿用原字段兼容和路径校验。 |
| 两套 Agent | `/api/agent/*` 和 `/api/extraction/*` 已有会话、消息、排队、审批、文件和环境接口 | 为允许的操作逐一建立映射，不透传通配路径。把流式订阅转为短调用：打开流、按游标读取、取消、超时释放。权限回复绑定用户界面、会话和待审批请求。 |

<a id="delivery"></a>

## 5. 实施顺序与验收

所有阶段均待实施。阶段 0 先验证最可能改变设计的宿主限制；后续逐块接通真实数据。每项以第 2、3 节编号记录实现路径、测试和截图，只有全部通过才算原 GUI 交付。

| 阶段与依赖 | 交付范围 | 进入下一阶段的条件 |
| --- | --- | --- |
| 0. 宿主验证 | 第 2.1 节，G01 至 G03 的原界面样例 | 记录无系统 Node 启动、安装启用、服务握手、`getHostCapabilities` 和 `-32601` 降级。验证双入口、侧栏底部、单文件 CSS、懒加载、延迟偏好首帧和任务交接。仅 CLI 校验不放行。 |
| 1. 共用基础，依赖 0 | H01、H02、H06 至 H08、N01 至 N06、G01 至 G05 | 验证实例认证、租约强杀、流背压、上传摘要、双视图事件、非默认 YAML 恢复、路径和动作越权负例。当前阶段已实现操作须全部对账，未实现项拒绝调用。 |
| 2. 配置与建项，依赖 1 | G06 至 G07、S01 至 S07、P01 至 P09 | 建项和旧数据导入通过。实测凭据助手、票据失效和未保存连接的拉模型/测试/取消；检查三态绑定、四种默认、缺失引用零外发、掩码保留和配置冲突。 |
| 3. 双模式任务，依赖 2 | T01 至 T06、第 4 节协议 | 校验 8 个工具、逐句还原、占位符钩子及单批调度；Gal、Novel、自动模板分别双向续翻并核对重建。覆盖跨会话接手、回执丢失、保存失败和重启。 |
| 4. 文本与术语，依赖 2、3 | C01 至 C05、D01 至 D05、H05 | 搜索、替换、问题过滤、词典跳转、AI 人名、GenDic 与输出检查通过。缓存变更集能拒绝过期写入；对照未改字段、字典和文本行顺序，不比较 YAML 注释排版。 |
| 5. 原翻译 Agent，依赖 3、4 | H03、A01 至 A09 | 按[内置交接改动表](contracts/translation.md)验证用户选择、审批拒绝、待接手卡、取消和正式任务衔接；复测旧会话、流式恢复、队列、子 Agent、预览、撤销和记忆。 |
| 6. 原提取 Agent，依赖 2、5 | H04、E01 至 E05，复测 A02 至 A05、A09 | 临时游戏目录走完环境检查、提取、建项、翻译、构建、回填；验证工作区边界和原生工具契约。 |
| 7. 打包与回归，依赖 1 至 6 | N07、S08、所有编号的交叉验收 | 从仓库外启动，实测只读安装树、离线提取、Windows 占用、停服更新和旧数据恢复。完成允许表逐项正例与拒绝用例，分别报告桌面、浏览器、App 和未测平台。 |

### 5.1 端到端验收场景

| 场景 | 操作与通过标准 |
| --- | --- |
| 原版界面对照 | 同一组临时数据、语言、主题和字号，截取桌面版与插件全页的 10 个路由入口及 5 个项目页签。对照导航层级、控件、表格、图标、空态、错误、弹窗和滚动；差异仅限已登记的宿主适配与新增方式选择。 |
| 小窗口与重开 | 至少覆盖 1440×900、1024×768 全页和 420×800 侧栏；分别试中英文、深浅色、关闭动画。输入未保存文本后切项目、关闭、重开，并模拟视图被回收；可恢复草稿且不会自动覆盖磁盘。 |
| 双向续翻 | 两个文件含重复原文、脚本变量、换行和术语。试译后中停、重启、换方式续翻，再反向执行。核对每句来源、`transl_cache`、`gt_output` 和问题列表；缓存全命中时两种方式均不请求新译文。 |
| 失败与并发 | 测试重复接手、重复提交、过期批次、写入被占用、API 限流、连续三轮无进展、两个视图同时启动和桌面端写入冲突。每项只产生一次预期写入，失败不切换方式。 |
| 完整编辑流程 | 原文搜索定位 → 修改译文 → 字典命中 → 添加重翻词 → 复查问题 → 构建输出。检查大文件分页前后定位不漂移、历史可追溯、旧字段仍能读取。 |
| 两套 Agent 联动 | 模拟提取会话创建项目，翻译会话发起任务、等待审批、断线、恢复并查看差异，回到提取工作区读取输出。检查取消与拒绝后没有继续写入，原会话可再次打开。 |

### 5.2 自动化与实机验证

- 契约先行：校验 JSON Schema 自身、四个方向的示例和无效输入；额外用有状态测试检查 ID 集合、标记序列、重放与持久化。允许表校验分三层：清单结构与源码路径覆盖、TS/后端处理器对账、真实 HTTP 正例与越权反例。文档期只验证第一层，不能据此声称后端已实现。
- 后端使用临时 `GALTRANSL_DATA_DIR`、`GALTRANSL_APP_SETTINGS_PATH` 和真实本机 HTTP 服务。扩展 `test_translation_scope.py`、`test_server_cache_source_fallback.py`、`test_model_api.py` 等，增加任务单、批次持久化、跨进程互斥、GUI 权限和事件游标测试。运行相关 pytest，提交前跑全量。
- 前端在 `desktop/tests/` 沿用 `node:test`、`load-typescript.mjs` 和 `react-test-renderer`，覆盖宿主能力缺失、路由、交接、分页、草稿、断线及去重。同步 `lib/api.ts`、`pages/extraction/api.ts`、中英文资源；新增内置 Agent 工具时同步工具表、权限、预览和标签。
- 在 `desktop/` 运行 `npm test`、`npm run build`、`npm run i18n:check` 和新增的 `npm run build:agy`。若触及 Rust 外壳，按仓库约定先准备本地提取资源，再运行 `cargo check --locked` 和后端生命周期测试。
- 对组装包运行 `agy plugin validate ./build/agy-plugin --strict --json`，再在目标 App 里核对 `global`、`aux_pane` 两个入口和交接。不把浏览器模拟或清单校验当作 App 实测。构建脚本、安装及配置说明同步 `README.md`、`README_EN.md`、`desktop/README.md` 和受影响的模块文档。
- 自动化测试只用模拟 Agent、本机模拟模型和离线夹具。断言 Antigravity 模式不调用第三方翻译 API，API 模式不派发给宿主 Agent。真实项目、真实模型长任务和付费额度验证另行授权。

### 5.3 设计期检查记录（2026-12-30，Windows）

| 范围 | 已核实 | 仍需验证 |
| --- | --- | --- |
| 环境 | 本机 App 文件版本 `2.43.1.0`，`agy` 不在 PATH，`$env:USERPROFILE\.gemini\bin\agy.exe` 可执行，CLI `1.5.18`。系统 Python `3.13.9`、Node `24.22.1`，仓库缺 `.venv` 和本地 Vite。 | 实施前按仓库要求准备 Python 3.11 虚拟环境、Node 22 和锁文件依赖，确认原桌面构建基线。 |
| 清单 | 使用临时 `plugin.json` 和运行目录契约中的 `mcp_config.json` 跑 `plugin validate --strict --json`，识别 1 个 MCP 服务，0 错误、0 警告，只有未放 logo 的提示。 | 临时清单不含可执行服务、GUI 或 Skill。未安装插件、未启动 MCP，完整组装包与阶段 0 App 实测待实施。 |
| 契约 | 8 个工具的 16 个方向可独立校验；检查控制工具错误回执、模式互斥、批次往返和控制字符。145 个 GUI 操作、8 项排除，覆盖提取模块 20 个动作，保留 69 个功能与适配编号。 | 这是静态检查。运行时权限、令牌隔离、流恢复、原生窗口、跨进程写入及跨平台打包均未据此判定通过。 |
