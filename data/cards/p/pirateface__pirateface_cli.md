# pirateface/pirateface_cli

⭐ 167 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 个人维护

**通过 BitTorrent P2P 分享/下载 Hugging Face 模型的 CLI**

pirateface_cli 是一个 Python 命令行工具，通过 BitTorrent 网络下载 Hugging Face 模型，并提供 HF hook：transformers、diffusers、hf download 的请求可改由 swarm 拉取，文件先经 HF SHA-256 校验，离线时用 torrent 分片哈希校验；模型不在 swarm 或节点停滞时回退到 Hugging Face。提供 magnet/infohash 下载、torrent 构建（pf work，流式哈希带断点续传）、DHT 指针发布与解析（pf keep，BEP 44）、索引镜像同步等功能。需 Python 3.12/3.13，通过 uv 安装。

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

- transformers/diffusers/hf download 的 HF hook，从 swarm 拉取模型文件
- SHA-256 与 torrent 分片哈希双重校验，站点宕机时用镜像索引继续下载
- pf keep 用 DHT（BEP 44）发布/解析 repo id 到 torrent 的指针，无需服务器
- 对接 qBittorrent、Transmission 与 Ollama 模型目录

## 适用场景

- 在 Hugging Face 之外用 P2P 方式下载模型
- 为下架模型发布可发现的 magnet 指针
- 为排队的模型请求构建 torrent 做种

## 场景标签

 · 领域:AI 基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L11: For the Hugging Face hook (transformers, diffusers, `hf download` pulling from the swarm), install into the environ
> L24: pf download org/model      # download into the Hugging Face cache (--local-dir DIR for a folder)

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 12 --> 181
    line [26, 29, 31, 32, 35, 37, 40, 117, 160, 167]
```

2026-11-19 26 → 2026-12-17 167（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `46ac1c484a65` · [字段定义](../../DATASET.md)*
