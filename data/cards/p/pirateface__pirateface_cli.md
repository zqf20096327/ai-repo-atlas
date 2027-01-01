# pirateface/pirateface_cli

⭐ 235 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**P2P 分享 Hugging Face 模型的 BitTorrent CLI 工具**

pirateface_cli 是一个命令行工具，通过 BitTorrent 协议从 Pirate Face 做种网络下载 Hugging Face 模型。提供 HF hook：transformers、diffusers 与 hf download 会从 swarm 拉取文件，文件经 Hugging Face SHA-256 校验后方可信任，模型不在 swarm 时回退到 Hugging Face 官方源。支持 magnet/infohash 下载、模型做种、torrent 构建工作器（含租约、断点续传、检查点机制）与 Smart Seeding 状态监控。需要 Python 3.12/3.13，Windows 需 VC++ Redistributable。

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

- transformers/diffusers/hf download 自动改从 BitTorrent swarm 拉取模型
- SHA-256 校验后信任文件，swarm 不可用时回退 Hugging Face
- pf work/seed 支持 torrent 构建、做种与 JSON 事件监控
- 断点续传与并发哈希（--hashing-threads）

## 适用场景

- 通过 P2P 方式获取 Hugging Face 模型文件
- 为模型分发网络做种以扩大 swarm 覆盖
- 在不改动现有 HF 工作流的情况下接入 P2P 下载

## 场景标签

 · 领域:机器学习基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L39: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 255
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220, 223, 224, 225, 228, 232, 234, 235]
```

2026-12-03 32 → 2027-01-01 235（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6eafee95107e` · [字段定义](../../DATASET.md)*
