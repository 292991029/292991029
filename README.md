# 292991029

系统底层、开发工具与量化/数学研究。偏好 **Rust / Go / C# / Python / TypeScript**、离线优先与可复现验证。

## 系统与底层基础设施

- [**LongKernel**](https://github.com/292991029/LongKernel) — 裸机 RISC-V 64 位（RV64IMAC / Sv39）微内核，支持 COW 快照、因果局部回滚、多核分叉试跑与黑盒竞态检测
- [**01-lsm-raft-kv**](https://github.com/292991029/01-lsm-raft-kv) — 从零用 Rust (Edition 2024) 实现的 LSM-Tree + MVCC (SI/SSI) + Raft 分布式 KV 存储引擎，含 Sans-I/O 确定性仿真与故障重放
- [**05-vectorized-sql-engine**](https://github.com/292991029/05-vectorized-sql-engine) — 纯 Rust 向量化列式 OLAP SQL 查询引擎（AVX2 SIMD、Morsel-Driven 并行、Parquet/CSV 扫描与 DuckDB/SQLite 差分验证）
- [**04-ebpf-observability-probe**](https://github.com/292991029/04-ebpf-observability-probe) — 基于 Linux eBPF (CO-RE) + Go 的零侵入 L4/L7（HTTP/1.1、Redis、MySQL）与 OpenSSL TLS 可观测性探针
- [**archimedes-rs**](https://github.com/292991029/archimedes-rs) — 基于 Rust 与 `rapier2d-f64` 的确定性 2D 机械仿真引擎

## Web 与 Windows 桌面工具

- [**ForkCast**](https://github.com/292991029/forkcast)（[在线 Studio](https://292991029.github.io/forkcast/)） — 可随时暂停并接管的浏览器端 WASM Bash 终端录像播放器，零后端、可嵌入 `<fork-cast>` Web Component
- [**EnvScope**](https://github.com/292991029/EnvScope) — 离线 Windows 桌面工具，对比便携软件与 Python 整合包差异、追踪 DLL/依赖变化并通过 A/B 副本核对修复
- [**LastBatch**](https://github.com/292991029/LastBatch)（[下载](https://github.com/292991029/LastBatch/releases/latest)） — 离线 Windows 文件分批整理、全局快捷键搜索与整批拖拽工具
- [**FileLens**](https://github.com/292991029/FileLens)（[下载](https://github.com/292991029/FileLens/releases/latest)） — 离线对比本地文件夹与 ZIP 备份内容，找出遗漏文件
- [**价目镜 jiamujing**](https://github.com/292991029/jiamujing)（[下载](https://github.com/292991029/jiamujing/releases/latest)） — 本地只读的 Microsoft Edge 比价扩展（淘宝 / 天猫 / 京东 / 闲鱼），默认无联网、无 LLM

## 数学与量化研究

- [**dayline-math**](https://github.com/292991029/dayline-math) — 中英双语数学研究文稿（LaTeX/PDF）与可复算脚本，涵盖概率、离散优化、社会选择与市场微观结构
- [**math**](https://github.com/292991029/math) — Borda 选举委员会全员更替最小规模预印本及标准库复核程序
- [**dayline-research**](https://github.com/292991029/dayline-research) — Dayline 本地技术研究、宏观证据与联合复盘工作台及脱敏研究档案

## 像素美术与创意项目

- [**云汀岛 YuntingIsland**](https://github.com/292991029/YuntingIsland)（[在线试看](https://292991029.github.io/YuntingIsland/) · [安装包](https://github.com/292991029/YuntingIsland/releases/latest)） — 离线像素动态壁纸，支持浏览器试看与 Wallpaper Engine
- [**xiaodot-ai-girls-pixel-art**](https://github.com/292991029/xiaodot-ai-girls-pixel-art) — 13 位像素风 AI 娘静态透明 PNG 素材与对齐锚点（逐项附署名与许可）
