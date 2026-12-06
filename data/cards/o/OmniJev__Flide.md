# OmniJev/Flide

⭐ 595 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 个人维护

**Jev 决策模型的高吞吐推理引擎， serving /v1/systemone API**

面向 Jev 类决策模型的推理服务基础设施，核心机制为 exact state forking：将一个模型状态分叉出多个问题，各问题单次前向传播完成回答，并对外提供 Jev /v1/systemone API。支持数十个决策模型家族及 Qwen/Gemma 聊天模型，支持文本、图像、音频输入与 LoRA 服务。安装方式为 uv pip 或 Docker 镜像；运行于 NVIDIA GPU（Linux/WSL2）、AMD Instinct GPU（Linux，需 ROCm 版 PyTorch）及 Apple silicon Mac（经 MLX）。Apache-2.0 许可，附 arXiv 论文与引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- exact state forking：一个状态分叉多个问题，单次前向传播回答
- 支持文本、图像、音频输入与数十个决策模型家族
- 提供 --session-cache、--batch-invariant、FP8/int8 量化等选项
- 提供 uv pip 安装与 Docker 镜像两种部署途径

## 适用场景

- 为 Jev 决策模型搭建推理服务并调用 /v1/systemone API
- 对大批量问题做高吞吐打标（如万级邮件多问题分类）
- 在 NVIDIA/AMD GPU 或 Apple silicon 上本地运行决策与聊天模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L63: uv pip install flide
> L67: docker pull omnijev/flide

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 653
    line [8, 29, 358, 445, 475, 489, 501, 508, 525, 538, 543, 545, 550, 553, 566, 571, 577, 582, 583, 584, 589, 592, 593, 595]
```

2026-11-01 8 → 2026-12-06 595（+587）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c619cf0c9b7d` · [字段定义](../../DATASET.md)*
