# pirateface/pirateface_cli

⭐ 220 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pirateface/pirateface_cli) · [官网](https://pirateface.co) · 组织维护

**用 BitTorrent P2P 从 swarm 下载 Hugging Face 模型的 CLI**

pirateface_cli 是一个 Python CLI 工具，通过 BitTorrent 从 Pirate Face 种子网络下载 Hugging Face 模型。安装后可挂接 transformers、diffusers 与 hf download，使 HF 下载从 swarm 拉取；文件经 HF SHA-256 校验，模型不在 swarm 或 peer 停滞时回退到 HF 官方源。提供下载、做种（smart-seed）、后台构建任务（pf work）、JSON 事件监控、断点续传、离线磁力索引，以及基于 BEP 44 的 DHT 指针发布（pf keep），使模型在离开 HF 后仍可被发现。需 Python 3.12/3.13，使用 uv 安装。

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

- 挂接 transformers/diffusers/hf download，使 HF 下载走 P2P swarm
- HF SHA-256 校验与回退机制，模型缺失时从 Hugging Face 正常下载
- pf work/seed 支持队列构建、断点续传、预算控制与 JSON 状态监控
- pf keep 通过 DHT（BEP 44）发布模型指针，模型下架后仍可解析

## 适用场景

- 在 P2P 网络中下载 Hugging Face 模型并保留 HF 缓存格式
- 为模型 swarm 做种，设置磁盘预算与做种目录
- 在 Pirate Face 站点不可达时用本地镜像索引继续下载
- 为可能从 HF 消失的模型在 DHT 上保留可发现性

## 场景标签

 · 领域:机器学习基础设施/模型分发

## 证据(README 行号)

> L3: Downloads HF models over BitTorrent from Pirate Face seeders.
> L29: For the Hugging Face hook (transformers, diffusers, `hf download` pulling from the swarm), install into the environ

## 星数曲线

```mermaid
xychart-beta
    title "pirateface/pirateface_cli 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 238
    line [32, 35, 37, 40, 117, 160, 167, 182, 195, 199, 204, 212, 214, 220]
```

2026-11-25 32 → 2026-12-24 220（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `af5c387e76f5` · [字段定义](../../DATASET.md)*
