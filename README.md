# CarrotJuicer（中文汉化存档）

> 本仓库是 [CNA-Bld/CarrotJuicer](https://github.com/CNA-Bld/CarrotJuicer) 的 fork 汉化存档，保留上游提交历史与署名；上游许可证为 MIT（见 [LICENSE](LICENSE)，Copyright (c) 2021 CNA-Bld）。Android 对应实现见 [xf8410/Riru-CarrotJuicer](https://github.com/xf8410/Riru-CarrotJuicer)（上游同为 CNA-Bld）。
>
> **非官方与风险声明**：本项目与 Cygames 及《赛马娘 Pretty Derby》官方无关，非官方工具。此类涉及客户端内部函数的历史工具可能违反游戏服务条款、触发反作弊或导致账号处罚，也可能因客户端版本更新而失效或造成崩溃。本汉化只做历史资料整理与只读观察、外部模拟方向的研究记录，**不提供安装、注入、绕过反作弊或自动化代玩教程**，不鼓励在正式账号或当前版本上使用；原始英文说明请以上游仓库为准。

## 这是什么（历史用途）

CarrotJuicer 是 2021 年《赛马娘 Pretty Derby》日服早期社区数据提取工具的源头之一：Windows 版通过 hook 客户端 `libnative.dll` 中的解密函数，把游戏与服务器之间往来的数据包（packet）保存下来，供研究者离线查看。后来许多育成辅助、数据站与模拟器所依赖的「响应包结构」「`race_scenario` 逐帧比赛数据」等认识，都可追溯到这一代工具与 [Hakuraku](https://github.com/sshz-org/hakuraku) 等配套查看工具。

它的历史价值主要在数据格式考古，而非现行可用性：上游 README 自述仅在 Windows 10 v21H1 上测试过，客户端此后已迭代多年（我方记录的现行日服 Android 客户端已到 versionName 2.34.0 一代），本存档**未经真机验证**，不应假设仍能工作。

## 上游记录的功能概览

以下为上游 README 与源码结构的历史记载摘要，仅作资料说明：

- **数据包保存**：捕获的请求/响应分别以 `*Q.msgpack` / `*R.msgpack` 形式落在游戏目录下的 `CarrotJuicer` 文件夹；响应可用 msgpack 工具（如 `msgpack2json`）离线查看，Hakuraku 提供过网页版查看界面。
- **辅助信息打印**（v1.2 起）：结合可选的外部数据文件 `CarrotJuicer/cjedb.json`（新马娘/支援卡上线后需更新，缺失时相关功能关闭），在控制台打印有助于育成决策的额外信息；同时尝试直接读取游戏数据目录中的主数据 `master.mdb`（`%USERPROFILE%\AppData\LocalLow\Cygames\umamusume\master`，内置 SQLite 引擎读取）。
- **配置 `cjconfig.json`**：与数据文件同目录，可调项及上游默认值包括 `save_request` / `save_response`（是否保存请求/响应，默认开）、`enable_ansi_colors`（控制台彩色输出，Windows 10 v1511+）、`enable_notifier` 与 `notifier_host` / `notifier_connection_timeout_msec`（默认 100ms）/ `notifier_print_error`（见下）、`aoharu_team_sort_with_speed`（青春杯队伍按速度排序，关则按评价分）、`aoharu_print_team_average_status_max_turn`（在指定回合前打印青春杯队伍平均五维，便于精确控制训练等级，默认 0 关闭）、`climax_print_shop_items`（巅峰杯打印商店物品）。配置缺项或解析失败时用默认值。
- **Notifier（通知器）**：启用后，每收到一个响应就向配置的监听地址（如 `http://127.0.0.1:4693/notify/response`）POST 原始响应 msgpack 数据；只支持单个监听者，多路分发需自写中间服务。该请求会阻塞游戏以避免竞态，连接超时默认 100ms；非 200 响应始终打印。
- **`race_scenario` 字段**：含比赛的数据包里常有一个 base64 编码字段（多名为 `race_scenario`），内含逐帧、逐马的比赛进程信息，是后来赛道模拟研究的重要数据来源；解析细节见 Hakuraku 的 README 与网页工具。
- **请求包格式观察**：`*Q.msgpack` 实际并非纯 msgpack——前 4 字节为小端整数 `offset`（观测值恒为 0xA6=166）；其后 52 字节 `[+0x04, +0x38)` 对同一客户端跨会话不变（未验证是按账号还是按客户端）；再后 114 字节 `[+0x38, +0xAA)` 每次请求不同；剩余部分为标准 msgpack，起始于 `+0xAA`（即 `offset + 4`）。去掉前 170 字节后可用 msgpack 工具查看。

## 源码结构（只读索引）

- `CarrotJuicer/`：C++ 源码——`hook.cpp`（解密函数 hook 与落盘）、`proxy.cpp`（`version.dll` 代理转发）、`responses.cpp` / `requests.cpp`（响应/请求处理与信息打印）、`edb.cpp`（`cjedb.json` 数据）、`mdb.cpp`（`master.mdb` 读取）、`config.cpp`（`cjconfig.json`）、`notifier.cpp`（通知器）。
- `CarrotJuicer.sln`、`vcpkg.json`：上游以 Visual Studio 2019 + vcpkg 构建（上游说明需 Visual C++ 2019 Redistributable）。本汉化存档未本地构建/运行，构建方式仅作历史记载，不作现行指导。

## 汉化说明

- 本次汉化（2026-12-24，xf8410）：仓库中文介绍、本 README 中文详细介绍。术语口径与我方赛马娘项目一致（育成、支援卡、主数据 `master.mdb`、逐帧 `race_scenario`、青春杯、巅峰杯）。
- 未汉化：源码内字符串与注释（多为 API 名、配置键、日志标识，改动可能影响解析与对照上游，故保留原文）；LICENSE 按 MIT 要求保留原文。
- 致谢：上游作者 CNA-Bld；上游自述本模块深受 umamusume-localify 启发。
