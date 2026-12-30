# GUI 操作、写入与启动契约

[返回总计划](../PLAN.md) · [具名操作清单](gui-operations.json) · [私有认证与传输](transport.md) · [模型与凭据](profiles.md)

## 1. H01：采用具名操作，不接受请求路径

选方案 B。保留 `lib/api.ts` 和 `pages/extraction/api.ts` 的页面入口，**逐个替换**内部 `apiRequest(path, init)`、提取 action、图片地址和 SSE 直连调用为类型化操作。桌面/浏览器适配器把操作还原成现有 URL、参数和返回值，保留原 HTTP、Tauri 和 `VITE_BACKEND_URL` 行为；插件适配器只提交操作名与结构化参数。不能把路径字符串原样交给 MCP，也不能把所有 `server.py` 路由自动公开。

`gui-operations.json` 是计划内可机读的允许表，不是已上线的路由。实现阶段由构建脚本读取同一份 JSON，生成 TS 操作名联合、参数校验和 Python 路由对照测试；不另抄第二份表。每条记录依次是唯一方法、后端固定模板、允许的查询字段、允许的请求体字段、权限类别。`?` 表示可选，其余必填。路径变量严格取自模板 `{...}`，每段独立编码。`excluded` 不是允许项。`/api/agy/` 下均为拟新增接口；其他路径的新增字段和限制适用于插件调用，旧客户端保留旧签名。

```json
{"operation":"cache.page","params":{"project":"p1"},"query":{"filename":"scene.json","config":"scenario.yml","offset":0,"limit":50},"body":{}}
```

- 服务只接受上述信封，以及写操作的 `operation_id`。禁止传 `method`、`url`、HTTP 头、额外字段、重复键或未经定义的嵌套结构。`project`、`project_id`、`grant`、`upload`、`blob`、`stream` 都是服务端授权对象的引用。后端校验所有者和用途，加载真实目录及选定配置名；不能凭 base64 路径、`session_id` 或用户自报的角色授权。
- `read` 只读授权对象；`write` 还要求当前视图写权限及幂等标识；`user` 还要求与对应用户操作绑定，越权根选择、凭据输入等必须在受信本机界面确认。自动 Skill 更新仅可用已保存的用户授权和已确认目录，`automatic:true` 本身不是许可。插件专用后端启用私有实例认证，覆盖所有路由及同进程 Agent 回调，拒绝缺凭证的直接请求；不开放通用代理。
- `body` 与 `query` 是桥接输入，不意味着后端已支持同名字段。后端将授权项目映射为 `project_dir`/编码 ID、将目录授权映射为路径，`images` 和 `upload_id` 只能引用本视图已封存的文件。`background.upload` 由 Python 解引用后交给原处理器。`agent.stream`、`extract.stream`、`names.translate` 在 Python 端订阅原事件源，Node 不持有 SSE 或缓冲；读、关闭、断档恢复和 `blob` 规则见[传输契约](transport.md)。
- 细化输入类型时从 `CacheSearchCondition`、`CacheSearchOptions`、`MemoryDraft`、`AppSettings`、`PluginSettingsEditor`、`pages/extraction/types.ts` 等生成封闭字段表。`bindings` 只接受相应角色的引用。`scope` 指定 `all` 或非空文件列表和可选句子区间，不能混用；`job.start` 的正文只能显式指定 `api`，无 `mode` 仅准许辅助任务，`job.offer` 固定宿主方式。`cache.history` 只允许 `list/diff`，`cache.revert` 只允许 `revert`，操作者元数据由本机生成。`extract.answer` 仅允许回答或审批二选一。`path` 仅允许工作区内相对路径，分页限制为非负 offset、1 至 200 行或最多 256 KiB/块。
- `profile.*`、`settings.update`、`preferences.apply`、`draft.save`、`config.patch`、`cache.patch` 的嵌套对象按各自白名单校验，禁止任意 JSON 透传。`config.preview` 与 `config.get` 都要脱敏。旧无条件 `PUT /config`、`cache/save`、桌面自动升级和不在表内的操作默认拒绝。
- **与模型分开**：`open_galtransl` 是入口；表中操作只能从 GUI 专用工具调用。正文工具单独映射到受权项目检查、任务创建、状态、停止和结果摘要；新增 `POST /api/agy/offers/{offer}/claim`、`POST /api/agy/jobs/{job}/next`、`submit`、`release` 供服务内部使用，不列入 GUI 表。`translation_status(release=true, operation_id)` 只释放该调用者的领取权。模型不能经 GUI 操作授予自己权限。

### 版本和条件字段

- `gui-operations.json` v2 的 `discriminators` 是路由分流条件。唯一性按 `(method, route, body.action)` 展开校验，同一路由多个操作必须声明互斥的动作集合；`list/diff` 不得进入 `revert`，未知动作拒绝。`exactlyOne` 每组必须且只能出现一个字段。`profile.models/test` 使用 `draft_id` 时 `draft_revision` 必填，已保存绑定禁止该字段。`agent.answer/permission` 可带原 `permission_mode`，但不能绕过 `request_id` 和会话检查；插件不允许失效审批兜底变成新消息。
- `galtransl_prompt_templates_overrides` 在偏好快照中另有单调递增的 `prompt_revision`，初值 0。所有模板共用这个独立版本号，只有模板覆盖实际新增、修改或重置才加一；改主题、语言、模型绑定不会影响它。`preferences.apply` 编辑此键时要求同时校验原版本，返回新版本；`inspect_project` 同步返回当前值。API 正文及应用模板覆盖的辅助任务提交时必须传入该版本，后端同锁取覆盖快照，冲突返回 `409 REVISION_CONFLICT`。未应用覆盖的操作不传。宿主正文用规范版本，不读取 API 模板覆盖。
- `bindings_revision` 为模型与默认绑定库版本，和 `prompt_revision`、项目 `config_revision` 相互独立。GUI 发送绑定时按[角色引用规则](profiles.md)校验，控制工具直接启动时把单个绑定装入 `bindings.translator`。重建和核对的 `preprocess_translator` 校验见[翻译契约](translation.md)。

## 2. 项目写入：先校验再替换

现状 `PUT /api/projects/:id/config` 使用 `_write_yaml_file` 整份写回，`/cache/save` 接收全量条目，`CacheHistory.project_lock` 不能代替跨进程互斥。下列是新能力，不能直接复用原路由当作满足条件。

1. **读与锁**：项目读返回文件内容摘要 `revision`，不存在用独立哨兵。所有受支持客户端的翻译、重建、GenDic、配置/缓存/姓名/字典写入、撤销和内置 Agent 写操作共用项目根下 `.galtransl-write.lock` 的 OS 独占锁。任务占用持续到收尾；任务内部写入复用锁所有权，不能自锁。其他写操作短持锁，读、状态和停止不与长任务争锁。未升级的外部编辑器不遵守锁，替换前再次比较版本；不宣称能完全消除不合作写入者的竞争。
2. **配置补丁**：`config.patch` 接受 `{config_file_name, revision, changes, secrets?}`。`changes` 是 `{op:"set"|"remove", path:string[], value?}` 列表，`path` 使用键数组，例如 `["common","gpt.contextNum"]`，点号属于键。按 UI 字段及插件 `SettingsSchema` 校验；禁止整根替换、越界键、重复路径及父子覆盖。映射按字段更新，列表整项替换须带原版本；连接按稳定行标识保留隐藏值。重读磁盘对象后合并，原有未知字段和未修改列表顺序保留。`config.preview` 用相同合并器只读渲染，不消费凭据票据。
3. **项目凭据**：`backendSpecific` 中令牌及 `proxy.proxies` 密码不能作为普通 `changes` 写入。未传、`keep` 或旧掩码均保留磁盘原值；替换/清空遵循 S03。本机替换项目自身密钥时告知会写入原项目格式，不能把 `credential_ref` 或掩码写入旧 YAML。先脱敏再渲染预览，禁止直接返回真实 YAML。沿用 PyYAML 的数据语义，**不承诺保留注释、锚点、引号或排版**，保存前展示此差异；保留原文件换行风格。
4. **缓存补丁**：`cache.page` 返回 `revision`、稳定行标识、原 `index` 和 `has_cache`。`cache.patch` 的 `changes` 只准对当前文件既有行做 `set` 或 `delete`；可编辑字段按 `ProjectCachePage` 和现有缓存字段白名单交集，旧键走现有兼容读取。校验行唯一性、原文和版本；不能提交 `problem` 等派生字段。重建问题和预览、保留未改行及顺序、写历史，首次翻译只走批次通道。替换预览返回各文件版本，执行、删除、撤销时校验全部目标。多文件批量保存逐文件报告，不谎报整体事务。
5. **失败**：持锁重读，版本不符返回 `409 REVISION_CONFLICT` 和当前版本，占用返回 `423 PROJECT_BUSY` 和允许查看的任务 ID，越权 `403`，非法补丁 `422`。校验失败零写入；同目录临时文件落盘后原子替换，写失败保留旧文件、草稿和可操作错误。GUI 允许重读、对比及重新应用，不自动强制覆盖。旧客户端可继续提交原格式，但也必须检查项目占用。

## 3. H07：启动与跨视图同步

选择显式存储适配器，不替换 `window.localStorage`。将 `i18n/core.ts`、`lib/api.ts`、`projectStorage`、`storedPreference`、`projectTabMemory`、`useResizableSidebar`、`permissionMode`、`App`、`Sidebar`、`GettingStarted`、各页面与草稿的直接访问改为共用 `storage` 门面。桌面/浏览器照旧读原原点存储并容忍不可用；插件实现同步 `Storage` 接口。CI 用 AST 检查全 `desktop/src` 的实际访问，含 `RenderErrorBoundary.tsx`、Agent 草稿和图片模块。仅注释提及不需改造，不能把文本匹配数当作调用点数。

```text
main.agy.tsx（只加载 SDK、桥和无业务依赖的 Storage 门面）
  -> 安装空内存镜像并握手，等待 preferences.snapshot / profile.list
  -> 填充允许键、绑定投影和版本，准备首帧语言、主题、动画
  -> 动态加载业务入口，初始化 i18n、App、公共启动函数
  -> initializeProjectStorage -> 仅原端执行旧默认值迁移
  -> applyAnimationsPreference -> installDocumentMotionPause
  -> installNativeContextMenuBlock -> 挂载 React -> 启动版本同步
```

`i18n/core.ts` 当前在模块顶层捕获 `globalThis.localStorage` 并实例化 `uiI18n`，只推迟 `render` 太晚。Rollup 内联动态导入可能提前执行模块。`build:agy` 将引导与业务分别构建，业务包封装为惰性工厂，拼进同一个 HTML；开发用 `await import()`，发布版在预载后才调用该工厂。不得用 `eval` 或假定 `inlineDynamicImports` 保持惰性。若预载失败，显示重试，不用空快照覆盖旧偏好。为发布产物做求值顺序测试：故意延迟恢复英文、深色、关闭动画，断言业务首次求值与首帧在预载之后。

### 阶段 0 单文件原型

1. 用两个独立 Vite 构建目标生成引导和业务 IIFE。业务产物在构建期包进 `function mountWorkbench(host) { … }`，整个函数体含 React、分包模块及副作用，预载前只声明函数。存储门面与连接通过 `host` 注入，业务包内用虚拟模块引用同一实例，禁止两份互不相通的内存镜像。`installDocumentMotionPause()` 和 `installNativeContextMenuBlock()` 由公共入口在当前 document 安装一次，销毁时清理，插件不干预宿主外层文档。
2. 业务包使用单入口、`inlineDynamicImports:true`、关闭模块预载和 CSS 分包。`App.tsx` 的 9 条 `lazy` 与 `ProjectLayout` 的 5 个子页继续返回 Promise，但不得联网拉 chunk。生产构建静态替换 `import.meta.env.DEV`，插件专用 URL 解析不使用 `VITE_BACKEND_URL`，不向宿主注入开发机环境。构建后拒绝残留运行时 `import.meta`、外部 `import()`、绝对静态路径和额外 JS/CSS。
3. 复制构建产生的 CSS 到单个 `<style>`，把图标、字体与图片转为内联资源，转义 HTML 结束标签。仅使用宿主允许的脚本、样式及图片来源，不启用 `eval`、外部 CDN 或通用 `connectDomains`。检查单页体积、样式优先级、主题首帧、无网络访问、9 个懒加载入口及 5 个页签可达。分别验证双视图与销毁重开，不假设 `ui/resource-teardown`。

### 镜像与事件

| 数据域 | 应保存的内容 | 远端更新在本视图的动作 |
| --- | --- | --- |
| 导航 | `galtransl-open-projects`、`galtransl-config-file`、`galtransl-last-active-project`、`galtransl-last-project-tab`、`galtransl-project-history`、向导父目录 | 先写配置文件名，再发 `OPEN_PROJECTS_CHANGE_EVENT`（目录数组）和 `PROJECT_HISTORY_CHANGE_EVENT`；相同目录换 YAML 也更新 `ProjectLayout` 的 memo 依赖。 |
| 模型 | 不进偏好库。取 `profile.list` 的脱敏投影、默认绑定和项目/会话绑定版本 | 发 `BACKEND_PROFILES_CHANGE_EVENT`（名称数组）和对应 `DEFAULT_BACKEND_PROFILE_CHANGE_EVENT`、`AGENT_DEFAULT_BACKEND_PROFILE_CHANGE_EVENT`、`GENDIC_DEFAULT_BACKEND_PROFILE_CHANGE_EVENT`、`SUBAGENT_DEFAULT_BACKEND_PROFILE_CHANGE_EVENT`（名称）；项目/会话绑定变更另加定向事件。 |
| 外观与记录 | `galtransl.ui.language`、主题模式、配色、字体、关闭动画、首页记录与两项上限、引导、侧栏宽度、背景版本 | 调语言实例的非回写更新；沿用 `THEME_MODE`、`THEME_PALETTE`、`CACHE_BROWSER_FONT_SIZE`、`DISABLE_ANIMATIONS`、`HOME_HISTORY_LIMIT`、`HOME_JOB_LIMIT`、`CUSTOM_BACKGROUND` 的 `_CHANGE_EVENT` 与现有 detail。 |
| 工作区 | 模板覆盖、每项目模板和连续重翻、会话选择/顺序、折叠、工作区开关、文本草稿引用 | 按项目/会话更新；`PROJECT_CONFIG_DIRTY_CHANGE_EVENT` 仅表达本地编辑状态。转录以服务端为准，不入偏好；图片、令牌、临时授权不持久化。 |

前台每 2 秒及重新可见时拉 `after=revision`，偏好变化流还携带模型及资源版本。服务端以 `origin_view_id`、`operation_id` 标记回执。先批量更新镜像、再由统一桥在本 iframe `window.dispatchEvent(new CustomEvent(...))`；复用已有常量和 detail，不重新调用写入 setter，忽略自己的回声和旧版本。断档取全量。未提交草稿与远端改动冲突时并存并提示。测试两个视图改默认、改非默认配置名、断线和重复事件，每次有效变更仅通知一次。

## 4. 阶段 0、1 的验证门槛

- MCP 服务在 `initialize` 读客户端 `capabilities.extensions`，有 `io.modelcontextprotocol/ui` 才注册 `_meta.ui.visibility: ["app"]` 的 GUI 辅助工具，独立检查 `com.google.antigravity/ui` 的入口列表。CLI 可能忽略可见性，非 UI 连接必须既不列出也不能调用辅助工具。能力声明本身不是身份验证。
- iframe 在 `app.connect()` 后用 `app.getHostCapabilities()` 判断 `serverTools`、`message`、`openLinks`。缺 `serverTools` 明示连接不支持并可重试；缺 `message` 用手工接手；缺 `openLinks` 可复制地址。可选侧栏文件定位用 `app.request()` 试 `com.google.antigravity/toggle-aux-pane`，捕获 `-32601` 走 N04，不假设存在同名能力键。
- 契约测试：从 TS 调用点和 Python 路由表分别提取具名操作，检查允许表的每个方法、路径、参数、权限及禁用理由。未实施的分组不注册，按阶段跟踪缺项；已注册操作必须通过真实本机服务合法调用和桌面原签名回归。新增未登记调用、重复键、已注册但无处理器或权限缺失阻断构建；发布前不得有未实施项。
- 负例：未知操作、伪造 URL/方法/认证头、多余字段、重复解码、路径穿越、链接越界、错项目/会话、旧请求 ID、读操作变撤销、把密钥放进普通偏好、未授权模型配置、绕过版本及向非 UI 客户端暴露写工具。断言未转发、未写盘、无模型请求。补测未知 YAML 字段、旧 token、遮罩保留、原注释策略、缓存跨页改动和项目占用。
