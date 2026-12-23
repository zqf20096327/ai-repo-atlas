# pirateface/pirateface_cli

⭐ 214 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 个人维护

**用 BitTorrent P2P 分享/下载 Hugging Face 模型的 CLI**

基于 libtorrent 的 Python CLI，通过 Pirate Face 的 magnet 索引以 BitTorrent 下载 Hugging Face 模型到 HF 缓存目录，提供下载钩子使 transformers/diffusers/hf download 走 P2P 群 Swarm；文件先按 HF 的 SHA-256 校验，HF 不可用时按 torrent piece hash 校验，模型不在索引中则回退 HF 常规下载。功能含构建种子、smart-seed 预算管理、离线 magnet 索引镜像、通过 BEP 44 在 DHT 上发布模型指针以保持模型可寻址。需 Python 3.12/3.13，经 uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HF 钩子：transformers/diffusers/hf download 自动改走 P2P Swarm
- SHA-256 与 piece hash 双重校验，Swarm 失败自动回退 HF
- pf keep 通过 BitTorrent DHT（BEP 44）发布模型 magnet 指针
- pf work 流式建种支持断点续传与并行哈希（1–256 线程）

## 适用场景

- 大模型权重通过 P2P 加速下载到本地 HF 缓存
- 为 HF 上的模型长期做种以保持其可获取
- HF 仓库被删除/无法访问时从离线索引恢复模型

## 场景标签

 · 领域:AI 基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L37: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 232
    line [31, 32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214]
```

2026-11-24 31 → 2026-12-23 214（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `db3fb9802f05` · [字段定义](../../DATASET.md)*
