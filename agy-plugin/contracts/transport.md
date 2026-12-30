# 插件私有 HTTP、事件与文件传输

[总计划](../PLAN.md) · [操作清单](gui-operations.json) · [启动和目录](runtime.md)

阶段 1 实现私有连接、通用流和分块设施；阶段 4、5、6 分别接入人名、翻译 Agent、提取 Agent。**Python 插件后端是唯一的流、游标和上传状态持有者**。Node 只做 MCP 适配、鉴权和短 HTTP 请求，不在每个 stdio 进程各自维护 SSE 订阅。

## 1. 私有实例

1. 启动器先设置 `GALTRANSL_*`，再启动 `run_backend.py --agy-private --host 127.0.0.1 --port 0 --ready-file <D/run/ready.json>`。新增开关只用于插件；未传时保留原桌面三字段握手、开发 HTTP 和浏览器 CORS。插件模式拒绝非回环绑定，`D/run` 仅当前用户可读写（POSIX 0700/文件 0600；Windows 使用当前用户限定的 DACL），目录或权限检查失败即停止。
2. Python 启动时独立生成随机实例 ID 和 32 字节随机令牌。先原子写 `D/run/<instance_id>.token`，再原子发布 `{"host":"127.0.0.1","port":49152,"pid":1234,"protocol":1,"instance_id":"…","token_file":"<instance_id>.token"}`。端口仅示意。就绪文件无令牌正文，文件名必须与实例 ID 对应；拒绝绝对路径、链接、目录跳转和旧实例。Node 在启动锁内核对 PID、后端进程路径、用户、生命周期锁和记录，读取令牌并通过受保护的 `GET /api/agy/instance` 核对实例与协议版本后才接入。
3. 每次请求发送 `Authorization: Bearer <token>` 和 `X-GalTransl-Instance: <instance_id>`。调用方限定本机实际地址，关闭代理和自动重定向，不把请求头传给模型、外部服务、子命令、iframe、MCP 结果或日志。令牌不通过参数或环境传递，后端保留内存副本，退出清理自己的文件；重启换令牌，旧请求不自动重放。此机制隔离非法网络请求，不能隔离拥有相同文件权限的本机进程。
4. 在 `server.build_handler` 统一入口（请求头解析后、读取 body 和分派前）覆盖 GET、POST、PUT、DELETE、OPTIONS、静态内容和 SSE。校验回环地址、Host、实例及唯一认证头，标准库恒时比较；缺失或无效返回 401，浏览器 Origin、预检和非回环请求返回 403，失败关闭连接。私有模式 `end_headers` 不发 CORS 许可，提取仍执行 `trusted_request`。禁止 `/api/update/*` 及旧的未脱敏配置出口；GUI/模型操作仍须各自的授权，实例令牌不替代项目权限。
5. `AGENT_REGISTRY` 在首次和恢复会话时注入同一进程私有客户端；`Agent/runner.py` 的 `_http_get/_http_post/_http_put` 通过 `Agent/backend_http.py` 仅向校验过的本实例附带认证。内置工具所需原操作由内部身份访问，外部 GUI 只能走允许表。恢复时重建客户端，不将令牌存入 `AgentState`、JSONL、插件数据投影或请求录制。

## 2. 三条流统一成事件页

`agent.stream`、`extract.stream`、`names.translate` 仍对应表中的原路由。适配器内部给这三种调用加 `Accept: application/vnd.galtransl.stream+json`，由 Python 复用原事件生产逻辑，创建订阅并立即回 `{stream_id,cursor:0}`。旧客户端继续收 SSE。插件不再二次请求自己的 HTTP 流；提取可直接消费 `EXTRACTION_RUNTIME.poll`，翻译会话复用 `_stream_agent` 的事件源，人名将 `_sse_send` 抽为可替换回调。新建人名流按 `operation_id` 去重，重连不能再发一次付费请求。

| 参数 | 约定 |
| --- | --- |
| 归属 | `stream_id` 为随机不透明 ID，绑定授权视图、项目和源会话/人名请求；只允许该视图读和关闭。重建视图须重新授权并从快照重订，不以旧 ID 授权。 |
| 读与重放 | `stream.read(cursor,limit)` 中 `cursor` 是该订阅**最后已应用事件序号**，不是字节、`after_step` 或提取 `after`。从 1 递增，返回 `{events:[{seq,type,data}],next_cursor,done,retry_after_ms}`，只给 `seq > cursor`，空页游标不变。消费后才推进；重读相同页按 `seq` 去重。未来游标 422。 |
| 调度 | 短轮询，不等待上游生成。每流最多一请求在途，有积压立即排下一页，空闲从 250 ms 退避到 2 秒。每视图并发总数 ≤4，所有流合用最多 2 槽，后台总共 ≤3，停止/审批优先。隐藏视图停止轮询，恢复先读快照。 |
| 体积与背压 | 每页 1 至 200 条，编码后 ≤256 KiB。大单条改用 `blob_id` 引用。每流环形缓冲最多 512 条且 ≤2 MiB，先淘汰已确认事件；读者落后时丢弃最旧页并返回 `409 STREAM_GAP`，禁止无提示越过缺口。不得因慢视图阻塞模型线程。单实例最多 32 条流，超出返回 429 和重试时间。 |
| 恢复 | 翻译 Agent 从 `status/transcript` 及 `after_step`，提取从 `session` 及 `after` 重建，原 `reset` 整体替换视图。人名流以启动时的 `operation_id` 作为 `request`，按原表行号去重。`names.snapshot` 按 `offset,limit` 取 `{rows,next_offset,watermark,stream_id,state}`，同一快照水位固定，末页后按 `watermark` 续读；视图重建重验授权后分配新订阅。无活动请求时仅展示已有结果，不自动再译。 |
| 结束与 TTL | `close`、`done`、`error` 为终态事件，消费终态后才 `done:true`。`stream.close` 幂等，翻译和提取只退订；人名显式关闭取消上游并保留有效行。90 秒无读释放订阅，未完成的人名流同时取消，终态缓冲保留 60 秒，人名快照保留 10 分钟；过期 410。重启不承诺恢复未保存的流数据。 |

## 3. 上传和只读对象

原始字节为计量单位；JSON 中二进制一律标准 Base64（有补位、无换行、无 data URL 前缀）。单块解码后 1 至 262144 字节，空文件直接 finish。示意的 ID 均由后端生成。会话结果仅给摘要，传输对象不可供模型工具读取。

| `blob.begin.purpose` | `scope` 与限制 | 允许的消费操作 |
| --- | --- | --- |
| `project_input` | `{project_id}`，单文件 ≤256 MiB，名称仅 basename | `project.import`，逐文件报告重复和冲突 |
| `background` | `{view_id}`，≤20 MiB，校验真实图片格式和尺寸 | `background.upload` |
| `agent_image` | `{agent,session_id,project_id?}`，`agent` 为 `translation` 或 `extraction`，新会话用后端分配的临时会话引用；压缩后每图 ≤2 MiB | 对应的 `agent.start/message` 或 `extract.message`；还须满足原消息体总限制 |

1. `blob.begin` 验证名称、大小、用途、配额和授权，返回 `{upload_id,offset:0,max_chunk_bytes,expires_in:600}`。临时文件仅存 `D/run/uploads/`，按随机 ID 命名，每视图最多 4 个、实例暂存总量 ≤512 MiB，超限拒绝。`scope` 中的 ID 必须与已授权上下文吻合。
2. `blob.append` 仅顺序追加，`offset` 为从零起的字节偏移，返回 `next_offset`；同一位置同一内容重试返回原回执。内容冲突或跳块返回 409 及期望位置；非法编码 422，超长 413，均不推进。
3. `blob.finish` 要求 `sha256` 为完整原始字节的 64 位小写十六进制摘要。复核长度、摘要、类型与授权，失败丢弃并报告 `UPLOAD_INVALID`；成功返回 `{upload_id,size,sha256,state:"sealed"}`。只有 sealed 可消费，禁止再追加。业务操作成功后删除暂存并保留去重回执，跨用途或换项目拒绝。`blob.abort` 幂等，仅删除本次暂存。
4. 上传空闲 10 分钟过期，封存后 5 分钟未消费自动回收。只读响应 `{blob_id,size,mime,sha256}` 用 `blob.read(offset,limit)` 读取 `{data,next_offset,eof}`，限定同一授权和版本，下载完整后核对摘要。只读对象空闲 5 分钟过期，流内引用至少保留到所属事件淘汰。每 30 秒及重启时清理无主暂存，不能清理项目文件。

验收：缺认证、旧实例、浏览器预检、跨视图/项目读写均失败；同进程 Agent 可回调且外部请求无私有头。模拟慢读、断线、超大事件、游标缺口、主动关闭和 TTL，确认审批可用、人名不重复扣费。分块测试空文件、随机字节、重放、错序、摘要不符、超额、取消和进程中断；对照原桌面 SSE 与就绪文件。
