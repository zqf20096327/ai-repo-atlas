# pirateface/pirateface_cli

⭐ 212 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 个人维护

**通过 BitTorrent P2P 下载 Hugging Face 模型的 CLI**

Python 编写的命令行工具，用 libtorrent 从 BitTorrent 网络下载 Hugging Face 模型：文件先对照 HF 的 SHA-256 指纹校验，离线时对照 torrent 分片哈希；模型不在 swarm 或对端停滞时回退到 Hugging Face 官方源。提供 hook 模式，使 transformers、diffusers、`hf download` 经由 swarm 拉取。支持断点续传、并行哈希、通过 DHT（BEP 44）发布模型指针使其在 HF 下架后仍可被找到，并可向 qBittorrent/Transmission 做种。需要 Python 3.12/3.13，依赖 Pirate Face 站点的磁力索引与账号 key。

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

- 经 HF SHA-256 或 torrent 分片哈希校验后写入 HF 缓存
- hook 模式使 transformers/diffusers/hf download 从 swarm 拉取
- pf keep 基于 DHT BEP 44 发布/解析模型指针，应对 HF 下架
- 索引分片本地镜像，站点不可达时仍可下载已列模型

## 适用场景

- 网络受限环境下以 P2P 方式获取大模型文件
- 在训练脚本中让 transformers/diffusers 的下载走 swarm
- 为模型做种，保证 HF 下架后仍可通过 repo id 找到副本

## 场景标签

 · 领域:模型分发/P2P 基础设施

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L19: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 230
    line [31, 32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212]
```

2026-11-23 31 → 2026-12-22 212（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b590fb03365f` · [字段定义](../../DATASET.md)*
