# pirateface/pirateface_cli

⭐ 235 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**从 BitTorrent 种子网络下载 Hugging Face 模型的 CLI 工具**

pirateface_cli 是一个 Python CLI 工具，通过 BitTorrent 从 Pirate Face 种子网络下载 Hugging Face 模型。提供 pf download 命令写入 HF 缓存，支持 magnet/infohash 原始目标下载；作为 HF hook 安装后，transformers、diffusers、hf download 的下载改从 swarm 拉取，文件校验 Hugging Face SHA-256，不可用时回退到 HF 官方源。还提供 pf work/pf seed 等做种与造种命令，含租约、断点续传、JSON 事件监控等机制。需 Python 3.12/3.13。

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

- pf download 将模型下载进 Hugging Face 缓存，支持 magnet 与 infohash 目标
- HF hook：transformers/diffusers/hf download 经 swarm 拉取，SHA-256 校验并自动回退 HF 源
- pf work 从 Xet 流式读取模型构建 torrent，支持断点续传与并发哈希
- pf seed --status 输出本地做种节点与造种 worker 的 JSON 快照

## 适用场景

- 通过 P2P 网络下载 Hugging Face 上的模型权重
- 运行本地做种节点为模型分发贡献带宽
- 为大型分片模型批量造种并保持做种

## 场景标签

 · 领域:模型分发/P2P 基础设施

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L39: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che
> L44: pf download org/model      # download into the Hugging Face cache (--local-dir DIR for a folder)

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 255
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220, 223, 224, 225, 228, 232, 234, 235, 235]
```

2026-12-04 32 → 2027-01-02 235（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4da2e2148fa2` · [字段定义](../../DATASET.md)*
