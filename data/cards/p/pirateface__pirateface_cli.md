# pirateface/pirateface_cli

⭐ 228 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**用 BitTorrent P2P 下载/做种 HF 模型的 CLI**

一个 Python CLI（pf 命令），通过 BitTorrent swarm 从 Pirate Face 种子下载 Hugging Face 模型，并提供 HF hook：transformers、diffusers、hf download 等工具的下载被重定向到 swarm，文件以 Hugging Face 的 SHA-256 校验后才被信任；未收录或无 peer 时回退到 HF 官方下载。功能覆盖模型下载、magnet/infohash 目标、pf work 构建 .torrent、租约与断点续传、smart-seed 做种、JSON 状态监控与统计输出。需要 Python 3.12/3.13，Windows 上 libtorrent 依赖 VC++ 运行库。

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

- HF hook：transformers/diffusers/hf download 自动改为从 P2P swarm 拉取
- 文件经 HF SHA-256 校验后才被信任，支持离线用 torrent piece hash 校验
- pf work 流式构建 torrent，支持断点续传、多线程哈希与做种预算管理
- JSON 事件与统计快照输出，可监控 worker 状态

## 适用场景

- P2P 方式下载 Hugging Face 上的大模型文件
- 为模型分发 swarm 长期做种并管理磁盘预算
- 把现有 transformers/diffusers 工作流的下载重定向到 swarm

## 场景标签

 · 领域:模型分发/开发者工具

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L31: For the Hugging Face hook (transformers, diffusers, `hf download` pulling from the swarm), install into the environ
> L39: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 13 --> 247
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220, 223, 224, 225, 228]
```

2026-11-29 32 → 2026-12-28 228（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ce3ff5dfb8ed` · [字段定义](../../DATASET.md)*
