# pirateface/pirateface_cli

⭐ 182 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**用 BitTorrent P2P 下载/做种 Hugging Face 模型的 CLI**

Python 命令行工具，通过 BitTorrent 网络从 Pirate Face 种子网络下载 Hugging Face 模型，同时提供 HF hook：安装后 transformers、diffusers、hf download 等 HF 下载路径改为从 P2P 网络拉取，文件经 HF SHA-256 或 torrent piece hash 校验；不在网络中或对端停滞时回退到 HF 官方源。支持从 magnet/infohash 原始下载、流式构建种子（pf work）、断点续传、通过 BEP 44 在 DHT 上发布模型指针（pf keep）、离线索引镜像，并可对接 qBittorrent/Transmission。需 Python 3.12/3.13，基于 libtorrent。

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

- HF hook：transformers/diffusers/hf download 自动改走 P2P 网络并回退官方源
- SHA-256 与 torrent piece hash 双重文件校验
- pf keep 基于 DHT (BEP 44) 发布/解析模型指针，模型下架后仍可发现
- pf work 流式做种，支持并行哈希与断点检查点

## 适用场景

- 用 P2P 方式分发/下载大模型权重
- 在 HF 访问受限时从种子网络获取模型
- 为模型仓库建立可被他人发现的长期做种备份

## 场景标签

 · 领域:模型分发/基础设施

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L19: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che
> L52: `pf keep` stores a pointer from a repo id to a torrent on the BitTorrent DHT (BEP 44), under a key anyone can deriv

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 197
    line [26, 29, 31, 32, 35, 37, 40, 117, 160, 167, 182]
```

2026-11-19 26 → 2026-12-18 182（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1d96edc78fc6` · [字段定义](../../DATASET.md)*
