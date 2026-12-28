# akandr/bc250

⭐ 461 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/akandr/bc250) · 个人维护

**在 AMD BC-250 APU 上用 Vulkan 跑本地 LLM 的完整搭建指南**

一份将矿板 BC-250（Cyan Skillfish APU，Zen 2 + GFX1013，16 GB GDDR6）改造为无头 AI 服务器的完整教程：覆盖硬件规格、Vulkan 计算路径与内核 GTT/TTM 参数调优、40 CU 社区补丁解锁、Ollama/llama.cpp 安装与模型基准（31–32 模型 tok/s、TTFT、上下文扫描），另含 Signal 聊天机器人、FLUX 图像生成管线、监控与职业情报系统等附属章节。代码 AGPL v3，文档 CC BY-SA 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40-CU 社区内核补丁解锁及 11 模型 A/B 基准（生成中位提速 1.32×）
- GFX1013 上 Vulkan 推理栈的完整搭建步骤与内核参数调优
- 31–32 个模型的吞吐、TTFT、上下文扩展与质量基准数据
- 附带 Signal 聊天机器人与 FLUX.2-klein-9B 图像生成章节

## 适用场景

- 手里有 BC-250 矿板想改造成本地 LLM 服务器
- 在 RDNA1.5 架构 GPU 上寻找可用的推理后端方案
- 参考低成本硬件上的模型基准数据选型

## 场景标签

`聊天机器人` `图像生成` `教程课程` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L21: > A complete guide to running large language models on the AMD BC-250 — a crypto-mining board built around AMD's Cy
> L23: > This document covers everything found so far: the hardware, the software stack, all benchmark data including thin
> L98: ## ░░ Contents

## 星数曲线

```mermaid
xychart-beta
    title "akandr/bc250 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 436 --> 463
    line [438, 440, 442, 443, 444, 447, 450, 451, 453, 455, 459, 460, 461, 461]
```

2026-11-29 438 → 2026-12-28 461（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ab9aeff37070` · [字段定义](../../DATASET.md)*
