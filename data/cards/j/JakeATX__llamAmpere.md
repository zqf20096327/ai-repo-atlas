# JakeATX/llamAmpere

⭐ 682 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系 GPU 优化的 llama.cpp 分支，长上下文本地推理**

llama.cpp mainline v1.0 的分支，针对 NVIDIA RTX 30 系（Ampere, sm_86）8–24+ GB 显卡调整：自定义 Ampere CUDA 内核、4-bit SJ-KVaRN KV cache（约 4× 降低会话显存占用）、Dynamic Tiered KV 主机内存故障转移、受限热专家 RAM + SSD 直读（--moe-ram-mib）、原生 .safetensors 目录加载与 EXL3 支持、--preset 一键预设。提供 Linux tar、Windows zip（捆绑 CUDA 12.4 运行时）与 Docker 镜像，内置 OpenAI 兼容服务器和 Web UI。README 附带各卡型在约 100K 提示深度下的基准表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 sm_86 CUDA 内核与 4-bit SJ-KVaRN KV cache（约 4× 降低会话显存）
- 8–12 GB 显卡经 LSA 支持最高 262K 上下文，24 GB 支持 1M 上下文档位
- MTP/DFlash 2 多 token 预测与自动 drafter 回退
- 发布 Linux tar、Windows zip（捆绑 CUDA 12.4）与 Docker 镜像，含 OpenAI 兼容服务器与 Web UI

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行大上下文 LLM 对话
- 8–12 GB 显存的显卡上加载 262K 上下文的量化模型
- 通过 OpenAI 兼容 API 和 Web UI 提供本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L72: 1. Download the **Linux tar** (Ubuntu 22.04+), **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime), or 

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 411 --> 706
    line [435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668, 676, 682]
```

2026-11-26 435 → 2026-12-25 682（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8b20526f619f` · [字段定义](../../DATASET.md)*
