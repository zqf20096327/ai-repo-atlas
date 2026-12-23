# amitshekhariitbhu/llm-inference-engineering

⭐ 578 · Markdown · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/amitshekhariitbhu/llm-inference-engineering) · [官网](https://outcomeschool.com/program/ai-and-machine-learning) · 个人维护

**LLM 推理工程系列教程：从 KV cache 到 GPU 优化**

由 Outcome School 创始人 Amit Shekhar 编写的 LLM 推理工程系列博客/视频聚合，按三部分组织：基础知识（自回归模型、Prefill vs Decode、Prefill-Decode 分离）、内存与注意力优化（KV Cache 及其压缩、Paged Attention、Flash Attention、GQA、MLA）、吞吐与延迟（Continuous Batching、Speculative Decoding、Medusa、EAGLE、N-gram 推测、MTP）。作者声明系列会持续增长。仓库本身不包含可安装的软件，仅索引教学内容。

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

- 按初阶→内存/注意力优化→吞吐/延迟的三部分结构组织内容
- 覆盖 KV Cache 压缩四种方法与 Paged/Flash Attention 等主题
- 每个主题提供博客与视频两种形式，系列持续更新

## 适用场景

- 系统学习 LLM 推理优化原理（KV cache、注意力机制、批处理）
- 为推理服务上线准备而查阅 TTFT/TPOT 等指标与优化手段
- 理解 vLLM、SGLang 等推理引擎背后的机制原理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Learn LLM Inference Engineering step by step - from KV cache, PagedAttention, and continuous batching to vLLM, SGL
> L11: # Part 1: The Basics
> L84: In this blog, we will learn about KV Cache - where K stands for Key and V stands for Value. We will also see why it

## 星数曲线

```mermaid
xychart-beta
    title "amitshekhariitbhu/llm-inference-engineering 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 520 --> 583
    line [525, 526, 529, 533, 534, 536, 537, 540, 542, 544, 545, 550, 554, 555, 563, 568, 570, 571, 572, 574, 576, 578]
```

2026-11-24 525 → 2026-12-23 578（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb8fa1d88788` · [字段定义](../../DATASET.md)*
