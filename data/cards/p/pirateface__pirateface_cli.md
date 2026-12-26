# pirateface/pirateface_cli

⭐ 224 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**开发者用 BitTorrent P2P 下载/做种 HF 模型的 CLI**

pirateface_cli 是一个 Python CLI，通过 BitTorrent 网络从 Pirate Face 种子下载 Hugging Face 模型到 HF 缓存目录，也可下载任意 magnet/infohash 目标。安装钩子后，transformers、diffusers 与 hf download 的请求改为从 P2P 网络拉取，文件先经 HF SHA-256 校验，网络失败时回退到 HF 官方下载。提供 pf work 任务队列（断点续传、租约、哈希检查点）、pf seed/smart-seed 做种（磁盘预算、并发哈希线程）与 JSON 状态监控。需要 Python 3.12 或 3.13。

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

- 通过 HF hook 使 transformers/diffusers/hf download 从 P2P 网络拉取模型
- 文件经 HF SHA-256 校验，失败回退 HF 官方下载（PF_HF_FIRST 可反转顺序）
- pf work 支持租约、检查点续传与 1–256 并发哈希线程
- JSON 状态/事件流监控 worker 阶段、字节进度与错误码

## 适用场景

- 用 P2P 方式下载 Hugging Face 模型而不直接走官方下载
- 为模型分发网络持续做种并管理磁盘预算
- 在受限网络环境下利用 BT 网络获取模型文件

## 场景标签

 · 领域:LLM 基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L37: Anything that downloads through HF (transformers, diffusers, `hf download`) now pulls from the swarm. Files are che
> L42: pf download org/model      # download into the Hugging Face cache (--local-dir DIR for a folder)

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 243
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220, 223, 224]
```

2026-11-27 32 → 2026-12-26 224（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `45a768e78546` · [字段定义](../../DATASET.md)*
