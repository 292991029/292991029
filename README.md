# 292991029

关注计算系统、数学与制度研究，以及能够实际解决问题的开发工具。以明确的问题、可运行的实现、可复算的证据为研究起点。

Research interests: computer systems, mathematics, institutional research, and practical developer tools. I value explicit assumptions, working implementations, and reproducible evidence.

**Rust · Go · C# · Python · TypeScript**　｜　离线优先 · 可复现验证 · 保留失败记录

## 从这里开始 · Start here

- **[LongKernel](https://github.com/292991029/LongKernel)**：探索计算任务的分叉、回滚、增量执行和结果合并。
- **[ForkCast 在线 Studio](https://292991029.github.io/forkcast/)**：可以暂停并接管的交互式终端录像。
- **[数学研究](https://github.com/292991029/math)**：中英双语文稿、证明及复核程序。

## 计算系统与基础设施 · Systems & infrastructure

| 项目 / Repository | 状态 / Status | 研究内容与入口 |
| --- | --- | --- |
| [LongKernel](https://github.com/292991029/LongKernel) | 研究原型 / Prototype | 裸机 RV64IMAC / Sv39 微内核；COW 快照、因果局部回滚、多核分叉和执行历史。 |
| [01-lsm-raft-kv](https://github.com/292991029/01-lsm-raft-kv) | 研究原型 / Prototype | Rust 存储引擎：LSM-Tree、MVCC（SI/SSI）、Raft，以及确定性故障重放。 |
| [05-vectorized-sql-engine](https://github.com/292991029/05-vectorized-sql-engine) | 研究原型 / Prototype | Rust 向量化 OLAP 查询引擎；AVX2、并行执行、Parquet/CSV 扫描和 DuckDB/SQLite 差分验证。 |
| [04-ebpf-observability-probe](https://github.com/292991029/04-ebpf-observability-probe) | 研究原型 / Prototype | eBPF CO-RE + Go 探针；L4/L7、OpenSSL TLS 流量观测及离线诊断。 |
| [archimedes-rs](https://github.com/292991029/archimedes-rs) | 研究引擎 / Research engine | Rust + Rapier2D f64 确定性机械仿真，面向可复现运输实验。 |

## 开发工具与桌面应用 · Developer tools & desktop

| 项目 / Repository | 状态 / Status | 用途与入口 |
| --- | --- | --- |
| [ForkCast](https://github.com/292991029/forkcast) | 在线演示 / Live demo | 浏览器内 WASM Bash 终端录像与分叉练习，零后端，可嵌入 Web Component。[在线 Studio](https://292991029.github.io/forkcast/) |
| [EnvScope](https://github.com/292991029/EnvScope) | 预览版 / Preview | 本地 Windows 环境诊断，对比软件包、追踪 DLL 与依赖变化，进行 A/B 副本核验。 |
| [FileLens](https://github.com/292991029/FileLens) | 可下载 / Downloadable | 对比本地文件夹与 ZIP 备份，找出遗漏内容和版本冲突。[下载](https://github.com/292991029/FileLens/releases/latest) |
| [LastBatch](https://github.com/292991029/LastBatch) | 可下载 / Downloadable | 按批次整理、搜索及拖拽近期保存的文件。[下载](https://github.com/292991029/LastBatch/releases/latest) |
| [价目镜 jiamujing](https://github.com/292991029/jiamujing) | 可下载 / Downloadable | Microsoft Edge 只读比价扩展（淘宝 / 天猫 / 京东 / 闲鱼），默认本地分析、无需 LLM。[下载](https://github.com/292991029/jiamujing/releases/latest) |

## 数学与量化研究 · Mathematics & quantitative research

| 项目 / Repository | 状态 / Status | 研究内容 |
| --- | --- | --- |
| [math](https://github.com/292991029/math) | 研究文稿 / Preprint | Borda 选举中委员会全员更替的最小规模；中英双语 PDF、LaTeX 及复核程序。 |
| [dayline-math](https://github.com/292991029/dayline-math) | 研究档案 / Working archive | 概率、离散优化、社会选择及市场微观结构的双语文稿与可复算脚本。 |
| [dayline-research](https://github.com/292991029/dayline-research) | 研究档案 / Working archive | Dayline 技术研究、宏观证据、联合复盘工作台及脱敏历史实验。 |

## 像素美术与创意项目 · Creative projects

| 项目 / Repository | 状态 / Status | 内容与入口 |
| --- | --- | --- |
| [云汀岛 YuntingIsland](https://github.com/292991029/YuntingIsland) | 在线演示 / Live demo | 离线像素动态壁纸，可用浏览器或 Wallpaper Engine 体验。[试看](https://292991029.github.io/YuntingIsland/) · [安装包](https://github.com/292991029/YuntingIsland/releases/latest) |
| [xiaodot-ai-girls-pixel-art](https://github.com/292991029/xiaodot-ai-girls-pixel-art) | 素材集 / Asset collection | 13 位像素风 AI 娘透明 PNG 与对齐锚点；逐项附来源、署名和许可。 |

## 关于验证与使用 · Verification & use

- 研究原型与数学文稿用于探索、讨论和复算；当前的实验记录不等同于生产级验收或同行评审。
- 可运行演示与下载入口按实际可用状态标注；构建方法、已知限制、测试与实验记录以各仓库为准。
- 原创代码、文稿和第三方素材按各仓库的 LICENSE / NOTICE 分别授权。

Research snapshots are works in progress. See each repository for its build and reproduction instructions, limitations, and licensing terms.
