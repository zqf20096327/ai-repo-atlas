# JakeATX/llamAmpere

⭐ 725 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系 GPU 优化的 llama.cpp 分支，长上下文本地推理**

基于 llama.cpp mainline v1.0 的分支，针对 NVIDIA RTX 30 系（Ampere, sm_86）显卡调优，覆盖 8–24+ GB 显存。提供定制 Ampere CUDA 内核、4-bit SJ-KVaRN KV 缓存、KV 到主存的分层卸载、MoE 热专家 RAM 上限与 SSD 直读、EXL3 权重加载、--preset 一键预设，以及 OpenAI 兼容的 llama-server 与网页聊天界面。以 Linux tar 和 Windows zip 二进制发布，需 RTX 30 系 GPU 与 R550+ 驱动，无需单独 CUDA toolkit。README 附带多组自测基准数据与量化档位说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定制 sm_86 CUDA 内核与 4-bit SJ-KVaRN KV 缓存（会话内存约减 4×）
- Dynamic Tiered KV 主存卸载与 MoE 专家 SSD 直读（--moe-ram-mib）
- 8–12 GB 显存档位支持 262K 上下文，--preset 一键配置
- llama-server 提供 OpenAI 兼容 API 与内置网页聊天界面

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行大模型长上下文推理
- 低显存（8–12 GB）环境下跑 262K 上下文对话
- 通过 OpenAI 兼容 API 在本地部署模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # llamAmpere
> L3: **llamAmpere** is llama.cpp (mainline v1.0) tuned for **NVIDIA RTX 30-series (Ampere, `sm_86`)** GPUs from 8 GB to 2
> L75: 1. Download the **Linux tar** (Ubuntu 22.04+) or **Windows zip** (`llama-server.exe`, bundled CUDA 12.4 runtime) fr

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 460 --> 749
    line [484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585, 588, 603, 635, 647, 651, 657, 668, 676, 682, 688, 696, 702, 713, 717, 725, 725]
```

2026-12-04 484 → 2027-01-02 725（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b126f5b1728f` · [字段定义](../../DATASET.md)*
