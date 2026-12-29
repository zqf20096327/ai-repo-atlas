# pirateface/pirateface_cli

⭐ 228 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 个人维护

**用 BitTorrent P2P 下载/做种 Hugging Face 模型的 CLI**

基于 libtorrent 的命令行工具，从 Pirate Face 种子网络下载 Hugging Face 模型到 HF 缓存目录；通过 hooks 让 transformers、diffusers、hf download 等走 P2P 通道，文件经 HF SHA-256 校验，不可用时回退到 HF 官方下载。还提供做种功能：pf work 可从 HF 流式读取模型构建种子（支持断点续传、检查点、租约机制），pf seed --budget 按磁盘预算做种，并输出 JSON 状态与统计快照。需 Python 3.12/3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HF 下载透明挂钩：transformers/diffusers/hf download 自动改走 P2P，SHA-256 校验后回退官方源
- pf work 流式构建种子，断点续传与 checkpoint 机制，不落盘选项
- pf seed --budget 按磁盘预算下载并做种，--stats-dir 输出 JSON 统计快照
- JSON 日志/状态输出（--log-json、--status --json），可监控 worker

## 适用场景

- 在多台机器间用 P2P 分发大体积模型权重
- 给社区做种以加速模型共享
- 限制磁盘用量地持续做种并监控上传状态

## 场景标签

 · 领域:AI 基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L39: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che
> L44: pf download org/model      # download into the Hugging Face cache (--local-dir DIR for a folder)

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 247
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220, 223, 224, 225, 228, 228]
```

2026-11-30 32 → 2026-12-29 228（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2ee14b13976e` · [字段定义](../../DATASET.md)*
