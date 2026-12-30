# 安装、数据与进程生命周期

[返回总计划](../PLAN.md) · [GUI 传输](bridge.md) · [凭据存储](profiles.md)

适用于阶段 0、1、6、7。首版按平台分别组装本机包。以下是拟交付目录，不是需要手工创建的目录。

## 1. 发布树与依赖

```text
build/agy-plugin/                         ${PLUGIN_ROOT}，运行时只读
  plugin.json
  mcp_config.json
  assets/logo.png
  skills/galtransl/SKILL.md               宿主工作流
  scripts/mcp-server.mjs                  stdio 服务及打包后的依赖
  ui/workbench.html                       内联业务包和引导
  contracts/{gui-operations.json,batch.schema.json,tools.schema.json}
  backend/
    galtransl-backend.exe                 Windows；其他系统去掉 .exe
    galtransl-prompt.exe                  独立 Tk 助手；macOS 对应签名应用包
    _internal/                            PyInstaller 依赖随构建保留
  resources/
    plugins/
    Dict/
    translation_guidelines/
    res/busybox64u.exe                    Windows；其余 res 资源按平台复制
    extraction-python/runner.py
    skills/sources.json
    skills/galtransl-project-handoff/
    skills/galtransl-galgamereverse-skill/
  licenses/
```

- `plugin.json` 采用原生格式，首版只写 `name`、`version`、`description`、`logo`；名称固定 `galtransl`，版本取 `GALTRANSL_VERSION`。`mcp_config.json` 的服务键固定 `workbench`，预期宿主名 `galtransl_workbench`，不在工具名里重复拼接。安装后检查实际启用状态；首次使用宿主正文不应提示 API Key。另用带 `variables` 的对照夹具验证安装后禁用和配置后启用流程。

```json
{
  "mcpServers": {
    "workbench": {
      "command": "node",
      "args": ["${PLUGIN_ROOT}/scripts/mcp-server.mjs"],
      "env": {"GALTRANSL_AGY_ROOT":"${PLUGIN_ROOT}","GALTRANSL_AGY_DATA":"${PLUGIN_DATA}"}
    }
  }
}
```

- `command` 严格为 `node`，`args` 为 `["${PLUGIN_ROOT}/scripts/mcp-server.mjs"]`。目标 App 按官方 MCP Apps 文档在系统 Node 不可用时回退到内置 Node；不直接调用 `agy-node.cmd`，不假定 PATH。阶段 0 须在无系统 Node 的机器实测。CLI/IDE 无此保证，只作文本客户端；若目标 App 版本无法回退，阻断发布，改为随包分发匹配平台的运行时并重新验证启动路径。
- `agy-plugin/package.json` 与锁文件声明 `@modelcontextprotocol/sdk` 及服务构建依赖；`desktop/package.json` 与锁文件声明 `@modelcontextprotocol/ext-apps` 和前端构建依赖。构建时内联服务依赖，安装后不执行 `npm install`。后端第三方包统一进 `requirements.txt`，打包检查动态导入、系统凭据后端和许可。
- 复用 `scripts/prepare_extraction.py` 的发布资源准备步骤，**预置离线提取 Skill**，记录来源版本和许可；发布缺必需资源直接失败，测试用本地夹具验证缺失提示。只有顶层 `skills/galtransl` 用于宿主。打包态 `sys.executable --extraction-python`，外部 Python 辅助脚本位于资源根的 `extraction-python/runner.py`。源码态使用仓库根 `run_backend.py --extraction-python` 与 `extraction_python.py`，不依赖 cwd。

### 构建前置检查

1. `build_release.py` 的插件扫描和 `scan_agent_hidden_imports()` 不能保证收齐新的服务模块。插件构建显式检查 `GalTransl.ModelProfiles`、私有路由、`keyring` 及对应平台密钥环后端、入口点元数据、助手 `_tkinter` 和 Tcl/Tk 库。对相应平台收集 hidden imports、二进制及许可；在无源码环境运行导入检查、假凭据窗口取消和凭据服务不可用回退，不以导入成功代替实际验证。
2. `scripts/prepare_extraction.py --local` 在缺上游目录时可导出零个文件。组装脚本必须核对最终 `resources/skills/galtransl-galgamereverse-skill/` 本身：非空 `SKILL.md`、上游版本对应清单中的实际文件数和逐项摘要、必需脚本/引用及许可。不能拿交接 Skill 或 `sources.json` 凑数。缺件、空目录、版本不明或摘要不符均阻断发布，负例用隔离夹具。
3. 分清三项结果：`agy plugin validate` 只验声明；启动 stdio 检查服务名、八个工具、两个入口与协议；最后从目标 App 验证安装、渲染、无系统 Node 回退与关闭重开。未通过前一项不进入下一项。

## 2. 路径归属

令 `R = ${PLUGIN_ROOT}/resources`，`D = ${PLUGIN_DATA}/galtransl`。stdio 父进程从上面的两个变量解析绝对路径，创建后端进程前设置下列环境。`session_store.SESSIONS_ROOT`、`AppSettings._SETTINGS_PATH` 在模块求值时即取路径；启动器、测试子进程和 pytest worker 都须先设环境再导入任何 GalTransl 模块。切换数据根的测试用新进程，不能只在已导入的进程中改环境。缺少变量时终止并提示，开发测试传入临时数据根。

| 环境变量 | 发布值 | 开发值 |
| --- | --- | --- |
| `GALTRANSL_RESOURCE_DIR` | `R`，不依赖 frozen 可执行文件猜路径 | 仓库根绝对路径 |
| `GALTRANSL_DATA_DIR` | `D`，首次创建并限制当前本机用户访问 | 独立临时目录 |
| `GALTRANSL_APP_SETTINGS_PATH` | `D/app_settings.json` | 同一临时目录下的 `app_settings.json` |

| 数据 | 位置与写入规则 |
| --- | --- |
| 程序、文件/文本/问题插件、BusyBox、解释器 | 仅读 `R` 和 `backend/`。后端模块用 `RuntimePaths`，禁止更新器或 GUI 写入资源根。 |
| 通用字典和规范 | `D/Dict`、`D/translation_guidelines`。原 `_seed_bundled_files` 只补缺失文件；新增插件专用版本清单记录上次随包内容摘要。升级时只更新未被用户改动的旧样本；用户修改、删除及无法判定来源的同名文件保留，候选新版放 `D/updates/<version>/` 供对比。引导逻辑与现有 seed 标记协调，防止再次补回用户已删文件。 |
| 提取 Skill | `R/skills` 作为只读离线种子，初次复制到 `D/skills`。新增 `RuntimePaths` 插件活动 Skill 目录解析，`Extraction/environment.py` 默认和旧设置回退都要调用；已显式授权的外部目录保留。安装/更新仅在活动目录暂存、校验后替换，不直接升级安装树，也不降级用户已更新的版本。 |
| 偏好、配置和凭据 | `D/ui/` 存偏好、草稿和版本；`D/models/` 存模型和绑定；凭据按 S03 分离。`D/app_settings.json`、`D/extraction/settings.json`、背景、登录状态沿用后端目录规则。仅本插件后端写。 |
| 会话与记忆 | `D/agent_sessions/`、`D/extraction/sessions/`、`D/mnemon/`，分别沿用 JSONL、原提取结构和 SQLite。单后端按会话串行写入，SQLite 使用原事务。 |
| 运行态与恢复记录 | `D/run/` 放启动锁、实例标识、私有就绪记录和短租约；`D/jobs/` 放任务单、批次确认和恢复摘要。过期租约可清理，不能因此删除未完成任务或用户缓存。 |
| 项目与工作区 | 保持用户所选位置。桌面与插件共同遵守项目锁；提取工作区同样按规范化绝对目录独占写入。用户明确指定的外部通用资源目录还需按实际目录加跨进程写锁。 |

**不与 `~/.galtransl` 同时写同一套全局数据。** `GALTRANSL_DATA_DIR` 已设时不走原默认迁移。增加显式导入：选择桌面数据/资源根，预览字典、规范、Skill、设置、会话、记忆和冲突，默认只补缺失项，排除凭据及路径授权。导入时停源端写入，JSONL 校验完整记录，SQLite 用备份接口，不复制活跃数据库文件；拒绝越界链接，冲突保留原件。原桌面内容不删除，之后两端不自动同步。偏好与模型绑定另按 S01 迁移。升级保持插件名和 `PLUGIN_DATA` 身份，卸载或改名不承诺自动保留。

## 3. 进程、回收和升级

1. 同一 `D` 下用 OS 独占锁串行发现和启动。按[私有实例契约](transport.md)的 `--agy-private`、就绪记录和独立令牌文件校验本机服务。后端持有生命周期锁；锁仍有效时不得只凭连接超时另启写进程。失效记录须在锁内核对后才能替换。
2. 每个 stdio 客户端建立唯一租约，每 10 秒续约，有效期 45 秒；后端每 5 秒按单调时钟清理。进程退出可主动释放，强杀也不泄漏引用。无租约、无任务和无落盘操作连续 60 秒后退出。后台 API 作业可运行至完成；宿主等待按[批次契约](translation.md)的独立时限取消，不能用进程心跳冒充 Agent 领批。待接手单 10 分钟过期，重启按期限重载，不占 worker。
3. 全局数据按单后端写锁和文件版本保护；复制种子、导入和升级持维护锁。异常重启先检查待提交日志、陈旧临时文件和活动实例，恢复完成才对外就绪。控制面仅供认证的本机启动器使用，禁止把生命周期操作列入模型可调用工具。
4. N07 升级顺序：先在安装目录外准备并校验新版本，停止接单，等待或由用户停止任务，持久化草稿和回执，正常退出后端及其自有子进程。禁用插件并等待所有 stdio 实例退出；Windows 文件仍占用时停止替换，提示关闭宿主后重试。再由宿主渠道替换包，重新启用并重启 MCP 服务、重开视图，核对三个版本及数据根。失败恢复旧包，保留 `D`，不调用桌面安装器。

验收用冷启动、两个并发 stdio、伪旧 ready 文件、强杀一个/全部客户端、运行中更新、Windows 占用、只读安装目录及跨版本样本冲突。检查后端实例数、锁回收、离线提取、旧会话与记忆恢复、用户字典和规范内容。所有时间参数是插件设计值，不是宿主保证。
