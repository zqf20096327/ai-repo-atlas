# OmniJev/Flide

⭐ 602 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 个人维护

**为 Jev 决策模型提供快速推理服务的引擎，采用状态分叉机制**

Flide 是面向 Jev 风格决策模型的推理基础设施，核心机制为 exact state forking：将一个状态分叉为多个问题，每个问题一次前向传播得到答案。它以 `/v1/systemone` API 提供服务，支持数十个决策模型家族及 Qwen、Gemma 等聊天模型，输入覆盖文本、图像、音频、视频。可在 NVIDIA GPU（Linux/WSL2）、AMD Instinct GPU 和 Apple silicon（经 MLX）上运行，通过 PyPI 或 Docker 安装，提供 FP8/int8 量化、张量并行、会话缓存等运行选项。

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

- exact state forking：一个状态分叉为三个问题，各自一次前向传播回答
- 支持文本、图像、音频、视频输入的数十个决策模型家族
- 提供 FP8/int8 量化、张量并行、会话缓存、HTTP 前端分离等选项
- PyPI 包与 Docker 镜像两种安装途径，附 arXiv 论文

## 适用场景

- 批量邮件分诊：对 10,000 封邮件各答 8 个问题
- 为智能体的下一步读取会话状态（session cache）
- 在 H200/MI210/Apple silicon 上部署决策模型推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L61: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 652
    line [29, 358, 445, 475, 489, 501, 508, 525, 538, 543, 545, 550, 553, 566, 571, 577, 582, 583, 584, 589, 592, 593, 595, 596, 596]
```

2026-11-08 29 → 2026-12-08 596（+567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `69b1ddc50149` · [字段定义](../../DATASET.md)*
