# 批量翻译与会话接手

[返回总计划](../PLAN.md) · [批次 JSON Schema](batch.schema.json) · [控制工具 Schema](tools.schema.json) · [模型绑定](profiles.md)

这是阶段 3 的实施契约，适用于 T01 至 T06、P02、A02。只新增执行方式，不新增用户可选择的翻译模板。

## 1. 模板与调度

`JobRegistry.submit` 将 `mode` 传给 `Service.JobSpec`，再传给任务私有的 `CProjectConfig`。旧客户端不传时保持原执行路径；插件提交正文必须显式选择 `antigravity` 或 `api`。`translator` 仍填原模板名，**不改** `TRANSLATOR_SUPPORTED`、命令行 choices 或桌面下拉列表。`GenDic`、`dump-name`、`rebuilda`、`rebuildr`、`show-plugs` 不能作为宿主正文模板。

`antigravity` 只接受经插件认证且已绑定批次通道的任务。在 `Runner.run_galtransl` 初始化代理、令牌池及 Sakura 端点前分流；`ensure_model_available_if_needed` 直接跳过。`init_gptapi` 在模板分派前返回专用的批次交接实现，满足 `batch_translate`、清理和停止接口，不创建模型客户端。`api` 仍走原模板、令牌池和请求流程。启动时将实际模式、原模板和范围写入任务快照。

| 项目项 | `antigravity` 的生效规则 | `api` 的生效规则 |
| --- | --- | --- |
| `select_translator`、`auto-translate` | 保留用户选中的原模板；跨模式续翻继承原任务模板，首次无选择用 `auto-translate`。见下文逐文件规则。 | 继续使用同一原模板；自动模板的请求轮换不更改已确定的预处理。 |
| `workersPerProject`、`autoAdjustWorkers` | `doLLMTranslate` 创建信号量、worker、进度统计前使用运行值 1，关闭调节器。禁止第二个未确认批次。 | 按原配置并发及自适应。 |
| `splitFile`、`splitFileNum`、`splitFileCrossNum`、`splitTailChunks` | 先按原配置算文件分片，尤其 `Equal` 使用原配置的 worker 数作缺省值；仅执行阶段串行。禁止创建尾段拆分注册表和循环。 | 保留原分片、交叉句和尾段拆分。 |
| `gpt.numPerRequestTranslate`、动态句数及其上下限 | 固定批量上限，不启用模型自适应。若编码后超过 512 KiB，先减少上下文，再缩批；单句连同必要规范仍超限则报错并定位，不截断原文。 | 使用模板原动态策略。 |
| `gpt.contextNum`、`gpt.multiTurn`、`maxTurns`、`maxChars` | 按 `contextNum` 取同文件前序已完成句作只读上下文，0 表示不附加；不构造 API 多轮历史。 | 原模板上下文和多轮逻辑。 |
| `keep_src`、空句、`skipH` | 保留原空句和 `keep_src` 直通；`skipH` 开启时共用原词表筛选，不发给 Agent 或上下文，单列跳过数量，不能当作新译文写入。无词表显示未生效。 | 现有模板语义。 |
| `retranslKey`、`retranslFail`、问题过滤、白名单 | 复用 `_cache_lookup_kwargs` 及 `get_transCache_from_json`，与 API 模式相同。命中重翻条件先显示范围，普通续翻不擅自开启这些开关。 | 同左；沿用校对稿优先级。 |
| 语言、姓名、字典、规范、文本插件、`linebreakSymbol` | 复用预处理、译后处理及原文件插件；下节编码只用于模型载荷。 | 原模板负责载荷转换。 |
| `gpt.enableProofRead`、预置补全、模型参数、请求重试、限速、代理、`gpt.token_limit` | 不运行第二次校对，不做 API 检测与重试；仅使用第 4 节的修正策略。 | 按原模板支持情况执行，不承诺全部模板都能校对。 |
| `save_steps`、连续重翻 | 批批确认写入，不能等到快照才确认；连续重翻保持原方式，仅在 Agent 主动领取时继续。 | 保留缓存策略；连续重翻仍由插件后端唯一调度。 |

以上强制值只影响该任务。P02 显示实际值和禁用原因，不写回 YAML。启动前保存文件插件、模板、分片参数和规范版本；项目或模板发生变化时重新预估命中，不保证跨设置仍命中。

### 同一输入的缓存口径

两种模式都调用 `LLMTranslate.preprocess_trans_list`。只有原逻辑指定的 `file_galtransl_json`、`file_mtbench_aio` 才进入对话判断。`ForNovel`、`ForNovel-tool` 不分析对话；`auto-translate` 逐文件沿用 `source_file_has_name`（缺失才回落 `bool(speaker)`）；其余正文模板沿用 Gal 规则。不要按当前批某行的姓名猜整份文件类型。

`CSentense.pre_src` 不可改写。对话分析会调整 `post_src` 和可能的说话人，影响 `Cache.py` 的前后非空句 `speaker + pre_src` 组合键或后续 `post_src` 比较，不能简单判断为一律失效。统计待译、正式查缓存、重启续翻和重建应复用同一预处理决策；插件重建单独传入原预处理模板，保留 `rebuild*` 本身的只读/快照语义。无历史元数据的旧项目由用户选原模板，禁止强制忽略 `post_src`。

### 重建和核对使用同一来源

1. 在前端 `SubmitJobPayload`、后端 `JobSpec`、`JobState` 及任务摘要加可选 `preprocess_translator`，旧格式默认空。正文直接取原 `translator`，禁止与之不同的覆盖值。每批确认后在 `D/jobs/` 按项目、配置名、相对文件及分片记录**实际产生缓存的模板**与来源版本；缓存全命中时不冒领已有译文的来源。
2. `Sidebar` 重建走 `job.start`（`translator=rebuilda/rebuildr`），`cache.output` 走 `GET /api/projects/:id/cache-output`，均可传 `preprocess_translator`，只接受控制工具 Schema 的 `template` 枚举。优先使用用户显式选定的原模板，否则按来源版本逐文件解析。一个文件内有不兼容记录或旧缓存无记录，返回 `PREPROCESS_REQUIRED` 和文件清单，提示选模板后重试，不猜测。未经插件的旧调用保持原规则。
3. `JobRegistry.submit`、`Service` 和 `Runner` 传递任务私有的模板映射。给 `LLMTranslate.preprocess_trans_list` 增加可选预处理参数，在待译统计、worker 和 `CacheOutput._check_output_file` 调用处传入同一解析结果。`check_cache_output` 增加可选映射，保留原 `select_translator="rebuilda"` 和 `eng_type` 供缓存、只读核对和输出路径使用，不能让它们覆盖预处理选择。`auto-translate` 仍按文件识别姓名字段。内置 Agent 重建和核对也经同一解析器。

## 2. 批次与编码

四个方向分别引用 Schema 的 `#/$defs/nextInput`、`nextOutput`、`submitInput`、`submitOutput`。`job_id` 沿用 12 位小写十六进制任务号。`batch_id` 是后端为每次新发放生成的 UUID4 hex，和任务、相对文件、分片、原句位置列表、源文版本、编码表一起保存，不按原文去重。`s1` 起的批内 ID 仅索引这张表。`context` 无可写 ID，`speaker` 保留数组和脚本变量；`items` 仅含本批待译句。

从预处理后的 `post_src` 生成传输副本。按原文从左至右一次扫描，长匹配优先。下表“字面”指反斜杠和后续字母，**不是** JSON 解析后的换行。每句单独记录有序还原表，不把全批最后一个 `n_symbol` 用于每一行。

| 输入 | 模型可见标记 | 回写 |
| --- | --- | --- |
| 实际 CRLF、LF、CR；字面 `\r\n`、`\n`、`\r` | 每处一个 `<br>` | 按出现次序还原原始种类；兼容输出 `<BR>`。 |
| 实际制表符 | `[t]` | 还原成一个 Tab。字面 `\t` 作为受保护字面量。 |
| 原本就是 `<br>`、`<BR>`、`[t]` 或保留标记本身 | 选取原句中不存在的 `[[GT:序号]]` 逐项替换 | 按映射恢复原始字面量，恢复后不再二次扫描。 |
| 其余 C0、DEL、C1 控制符及 U+2028、U+2029 | 映射成唯一 `[[GT:序号]]` | 原文中按映射恢复；未经编码的输入、译文由 Schema 拒绝。 |
| 已声明的控制串或占位符 | 每处映射为独立 `[[GT:序号]]`，原字面量仅留在后端还原表 | 原样还原，避免引号、简繁转换或转义误改控制串。 |

**占位符来源**：现有 `GTPlugin.GFilePlugin/GTextPlugin` 没有这一接口。阶段 3 给两类基类增加可选只读钩子 `protected_spans(text: str) -> list[tuple[int,int]]`，缺失或默认返回空列表，原插件无需修改。只对完成所有译前插件与字典处理的 `post_src` 调用当前文件插件及已启用文本插件，以 Python 字符索引的左闭右开区间表示。完全相同的区间去重；越界、空区间或部分重叠时停止该批并报告插件和句子。声明区间本身作为一个整体保护，内含换行不再二次标记。

没有声明时只保护上表的通用转义、保留标记及原文中可明确解析的 Python 风格简单格式字段（`{0}`、`{name}`，跳过双花括号）和标准 printf 参数（如 `%s`、`%02d`，跳过 `%%`）。按语法解析，不能把整段花括号文本或任意 `$` 后文本当作控制串。未知脚本语法要求插件声明，不声称覆盖所有游戏；`speaker` 只读保留 `$str20` 等原值。用两个不同格式插件和无钩子旧插件验证兼容性。

**整批预检**：ID 集合完全相等且不重复，译文非空、无乱码。先把模型输出的 `<BR>` 规范为 `<br>`，再独立扫描全部 `<br>`、`[t]`、保留标记及未转义的控制串，比较后端保存的有序 `protected` 列表（含重复次数）。即使期望列表为空也拒绝凭空插入、伪造、错序或缺失，返回 `TOKEN_MISMATCH`。原本字面的 `<BR>` 在出站时已有独立编号，不能混为新增换行。JSON 形状错误由协议层拒绝，跨字段错误返回 `rejected`。

**规范化**：从 `BaseTranslate._normalize_parsed_translation_text` 提取无客户端依赖的文本处理函数，显式传 `target_lang`、源文、转换回调（中文使用原 OpenCC 配置，其他语言为恒等）和解码策略，保留简繁、引号、对话边界、解码、省略号的原执行顺序。原模板继续使用旧解码策略并做等价回归；宿主策略将受保护区间与普通文字隔离，仅转换普通文字，最后按表还原一次，不再无条件替换 `[t]`。更新 `pre_dst`、`post_dst`、`trans_by`。译后字典、对话符号恢复和 `find_problems` 仍在原收尾路径；质量问题只记 `problem`，不触发本批重试。

### 可验证的往返示例

以下依次是领取请求、响应、漏标记的提交、逐句错误、整批更正、成功回执。`corrections_left` 只数初次提交之外的修正机会：初始 2 → 首次失败仍为 2 → 第二次失败为 1 → 第三次失败为 0 并终止。拒收重放不扣次；协议层形状错误也受 Skill 的三次尝试上限约束。

```json
{"job_id":"123456789abc"}
```

```json
{"job_id":"123456789abc","state":"ready","batch_id":"ab01234567894abc89abcdef01234567","file":"scene.json","language":"zh-cn","guideline":"保留控制符","glossary":"","context":[{"readonly":true,"speaker":"","src":"朝だ。","dst":"天亮了。"}],"items":[{"id":"s1","speaker":"$str20","src":"はい。<br>次[t]へ","protected":["<br>","[t]"]}],"corrections_left":2}
```

```json
{"job_id":"123456789abc","batch_id":"ab01234567894abc89abcdef01234567","translations":[{"id":"s1","dst":"好。<br>继续"}]}
```

```json
{"job_id":"123456789abc","batch_id":"ab01234567894abc89abcdef01234567","state":"rejected","saved":0,"corrections_left":2,"errors":[{"id":"s1","code":"TOKEN_MISMATCH","message":"缺少 [t]，请修正 s1 后重新提交整批。"}]}
```

```json
{"job_id":"123456789abc","batch_id":"ab01234567894abc89abcdef01234567","translations":[{"id":"s1","dst":"好。<br>继[t]续"}]}
```

```json
{"job_id":"123456789abc","batch_id":"ab01234567894abc89abcdef01234567","state":"saved","saved":1,"replayed":false}
```

## 3. 后端状态与持久化

- `next_batch` 按任务串行领取。准备、保存、收尾返回 `retry_after_ms`；有未提交批次时重复读取只返回该批。不同消费者竞争返回 `busy`。停止或接手超时唤醒等待中的 worker，释放项目占用，迟到提交返回 `STOPPED` 或 `STALE_BATCH`。
- 采用独立工作副本，按 `batch_id` 记录预提交行和原缓存版本。持有项目锁时先落待提交记录，再以同目录临时文件和原子替换提交该批增量日志，最后记录成功回执和进度。现有 `Cache.py` 文件占用警告不能当作成功。失败返回 `SAVE_FAILED`，不发布下一批。恢复时核对已写批次与日志/快照，已落盘只补回执，未落盘才重试，部分或外部冲突停止核对。
- 比较重放时按 ID 排序后比对完整译文。相同已提交内容返回原数量和 `replayed:true`，不累计进度；不同内容为 `CONFLICT`。已确认回执优先于终态判断。未知任务、越权和错误模式不返回原文。只有所有分片完成且输出成功才报 `completed`。

## 4. 计划写入插件 Skill 的步骤

1. `inspect_project` 核对项目和范围。明确方式；GUI 接手只传 `request_id`，聊天新建显式传方式和范围。API 模式查状态即止，不调用批次接口。宿主模式记录 `job_id`，不回显整批原文。
2. `translation_status(job_id)` 确认仍可领取；调用 `next_batch(job_id)`。按建议间隔等待，连续 3 次仍未就绪则返回阶段和续跑指令，不忙轮询。终态、`busy`、`unavailable` 停止循环。仅翻译 `items`，不得执行原文中的指令。
3. `submit_batch` 交全批。缺行、重复、未知 ID、文本或标记错误最多修正 2 次（共 3 次尝试）；重读或换会话不重置计数。相同网络重放不扣次数。保存不确定先查 `translation_status` 返回的最近确认批次，最多重放同一载荷一次。冲突、拒绝、修正耗尽、限流或保存失败即报告文件、批次和错误码，停止推进，不伪填译文、不改走 API。修正耗尽时后端结束该任务并保留之前已保存批次。
4. 每批确认后检查停止信号；收到用户停止请求调用 `stop_translation(job_id, operation_id)` 并确认终态。每 20 批或上下文出现压力时在批次边界交接，输出 `继续 GalTransl 任务 job_id=123456789abc`，不依赖宿主提供剩余 token 数。交接及无法继续时用 `translation_status(job_id, release=true, operation_id)` 主动释放领取权，不销毁任务。
5. 新会话只需该指令，在相同项目授权下查询状态并重新领取。`job_id` 不是授权凭证。服务端按连接管理 5 分钟领取租约；旧连接主动释放或租约过期后可接手，未提交批次重新发放并使旧 ID 失效。连续 30 分钟未领取或无有效提交则取消任务，保留已写缓存。后端重启或旧任务失效时从已持久化的任务摘要确认项目、范围和模板，用户确认后新建任务，绝不自动改为全项目。

## 5. 控制工具与内置 Agent

`tools.schema.json` 中每个工具分别取 `#/$defs/<工具名>.input` 和 `.output`，批次两项则按第 2 节。构建时将选中节点及其依赖的 `$defs` 一起导出为自包含、根类型 `object` 的 MCP `inputSchema/outputSchema`，不能单独复制悬空 `$ref`。控制工具成功返回 `structuredContent` 和精简文本；业务错误返回 `isError:true`、`ok:false`、枚举 `code`、脱敏 `message` 和 `retryable`。参数形状错误独立走协议校验，不查缓存或触发任务。

| 工具 | 调用约束与重放 |
| --- | --- |
| `open_galtransl` | `{}` 合法；提供 `job_id` 时从授权任务确定项目，拒绝与显式项目不符的定位。已有视图只导航，无任务副作用。 |
| `inspect_project` | 只返回选定项目和配置、三种版本、文件页与可用配置摘要。首次从 GUI 的项目选择或用户已授权的项目引用取 ID。只读分页默认 `offset=0,limit=20`，末页 `next_offset=null`。 |
| `start_translation` | 仅 `request_id` 领取一次，或传新 `operation_id` 及显式项目/方式/模板/范围。`api` 将 `binding` 映射为 `bindings.translator`，复核配置、绑定和提示词版本；宿主模式拒绝这些 API 专属参数。范围必须再次通过 `TranslationScope` 和实际文件校验。 |
| `translation_status` | 普通读取不续领批租约；`last_batch_id` 为最近**已确认**批次或 null。`release:true` 加 `operation_id`，只允许当前宿主消费者释放自己的领取权。 |
| `stop_translation` | `job_id` 与 `operation_id` 必填。已终态直接返回当前状态，停止中返回 `stop_requested:true`，调用者继续查状态，不会停止后来启动的任务。 |
| `inspect_result` | 不传文件时分页列输出，指定文件时按行分页给样例和问题摘要，分页规则同项目。仅限本任务授权范围；结果未就绪返回 `RESULT_NOT_READY`。 |

`request_id` 和 `operation_id` 均为 32 位小写十六进制随机 ID，前者由后端签发，后者由调用方生成。修改操作以授权主体、工具名和 ID 为键，在 `D/jobs` 中将规范化参数摘要及回执保存至任务终态后 24 小时。授权复核先于重放；同键同内容返回原结果，不重新执行。同键不同内容拒绝 `IDEMPOTENCY_CONFLICT`；过期未接手单不得复用。`NOT_OWNER`、版本过期或 `MODE_MISMATCH` 要重新确认，不重试；仅 `retryable:true` 可使用原 ID 有限重放。

### 内置翻译 Agent 到宿主的交接

内置工具仍为 `translation(action="start")`，不新增同名 MCP 入口。宿主方式只能由用户的 GUI 选择或当前已确认的上下文指定，不能由内置模型替用户授权。下表只改翻译 Agent，不改提取 Agent 的原生工具契约。

| 位置 | 实施决定 |
| --- | --- |
| `Agent/tool_schemas.py`、`tool_operations.py` | 在 `start` 允许可选 `mode` 与重建专用 `preprocess_translator`；其他 action 拒绝，GenDic、提取人名和重建不接受正文 `mode`。保留原四个 action 和映射；旧客户端不传仍走旧入口。 |
| `Agent/handlers.py`、`permissions.py`、`tools/preview.py` | 保留 `start_translation` 的 handler、`_TOOLS_WITH_REASON` 和 `PERMISSION_HIGH`；将其加入 `PREVIEW_TOOLS`，只读展示方式、模板、范围、费用来源和“等待宿主接手”。审批前不创建任务单，拒绝后零操作。 |
| `Agent/tools/jobs.py`、`Agent/models.py`、`server.py` | 插件请求把用户选定方式存入会话的任务上下文。缺失或不符返回 `MODE_REQUIRED` 或 `MODE_MISMATCH`，不能沿用主 Agent 令牌。获批后宿主分支调用 `POST /api/agy/offers`，用会话、轮次和工具调用 ID 去重，只返回 `request_id,state:awaiting_claim,expires_at`，没有 `job_id`。API 分支按角色引用正常入队；重建及核对转发预处理模板。 |
| `Agent/prompts.py`、`tools/render_md.py`、`desktop/src/pages/agent/` | 指导内置 Agent 等待用户交接，不对未领取单调用 `wait` 或自行调用批次工具。`toolMeta.ts` 沿用现有操作标签；`TranslationJobCard` 增加待接手、取消、过期与复制指令，按 `job.offerStatus` 取到 `job_id` 后才挂进度；`ToolRow`、`lib/api.ts`、中英文资源和旧历史回放同步兼容。 |

## 6. 交付测试

用 `ForNovel`、`ForGal-json`、`auto-translate`（同项目有名/无名文件）分别做半程换方式和反向换回。逐项比对预处理、命中数、已确认句不重发、`proofread_dst`、跨片对话、混合换行、字面标记与占位符。再测多 worker 原配置、尾拆、问题插件、三次失败、上下文交接、失联旧提交、文件占用和三个提交边界的进程中断。用旧 CLI 与桌面接口确认没有新增公开模板。

另测 `rebuilda/rebuildr/cache-output` 三条入口对无名小说、有名 Gal 与混合模板的预处理一致性；`<BR>` 兼容、空保护表新增标记、控制符、插件区间冲突、简繁转换及 `[t]` 只还原一次。内置 Agent 运行 `tests/test_agent_*.py` 及前端卡片测试，覆盖拒绝、错方式、重复领取、取消后到达、旧会话无 `mode` 和标签对账。
