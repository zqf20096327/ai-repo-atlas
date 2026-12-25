# amitshekhariitbhu/llm-inference-engineering

⭐ 580 · Markdown · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/amitshekhariitbhu/llm-inference-engineering) · [官网](https://outcomeschool.com/program/ai-and-machine-learning) · 个人维护

**LLM 推理工程系列教程清单：面向工程师讲解优化原理**

由 Outcome School 创始人 Amit Shekhar 维护的 LLM 推理工程博客/视频系列索引，按三部分组织：基础（自回归模型、Prefill/Decode 两阶段、Prefill-Decode 分离）、显存与注意力优化（KV Cache 及其压缩、Paged Attention、Flash Attention、GQA、MLA）、吞吐与延迟（Continuous Batching、Speculative Decoding、Medusa、EAGLE、N-gram Speculation）。每篇列出内容大纲并提供博文链接，声明系列将持续增长。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分三部分覆盖推理优化主线：基础、显存/注意力、吞吐/延迟
- 每篇博文附带主题大纲目录
- 含 70B 模型 GPU 显存计算教程与 Python 计算器
- 覆盖多种推测解码变体（Medusa、EAGLE、N-gram）

## 适用场景

- 系统学习 KV Cache、PagedAttention 等推理优化原理
- 为 LLM 服务部署选型理解 continuous batching 等机制
- 估算模型部署所需 GPU 显存

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Learn LLM Inference Engineering step by step - from KV cache, PagedAttention, and continuous batching to vLLM, SGL
> L13: **Note: This series will continue to grow as I write more blogs and create more videos on new topics. Keep learning
> L15: # Part 1: The Basics

## 星数曲线

```mermaid
xychart-beta
    title "amitshekhariitbhu/llm-inference-engineering 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 524 --> 585
    line [529, 533, 534, 536, 537, 540, 542, 544, 545, 550, 554, 555, 563, 568, 570, 571, 572, 574, 576, 578, 580, 580]
```

2026-11-26 529 → 2026-12-25 580（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cd068bcfb6bf` · [字段定义](../../DATASET.md)*
