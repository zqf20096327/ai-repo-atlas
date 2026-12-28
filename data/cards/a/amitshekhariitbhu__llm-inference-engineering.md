# amitshekhariitbhu/llm-inference-engineering

⭐ 582 · Markdown · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/amitshekhariitbhu/llm-inference-engineering) · [官网](https://outcomeschool.com/program/ai-and-machine-learning) · 个人维护

**LLM 推理工程系列教程：讲解 KV cache 到 GPU 优化**

由 Outcome School 创始人 Amit Shekhar 维护的博客/视频系列清单，按三部分组织 LLM 推理工程知识：基础（自回归模型、Prefill vs Decode、Prefill-Decode 分离）、内存与注意力优化（KV Cache 及其压缩、GPU 内存计算、Paged Attention、Flash Attention、GQA、MLA）、吞吐与延迟（Continuous Batching、Speculative Decoding、Medusa、EAGLE、N-gram 推测）。作者声明系列会持续更新。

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

- 按基础/内存与注意力/吞吐与延迟三部分组织的系列教程
- 覆盖 KV Cache 压缩、Paged Attention、Flash Attention、GQA/MLA 等主题
- 包含 70B 模型 GPU 内存计算与 Python 计算器内容
- 作者声明系列持续增长，会加入新博客与视频

## 适用场景

- 系统学习 LLM 推理优化原理（KV cache、PagedAttention、continuous batching）
- 为推理服务选型理解 vLLM、SGLang 等框架背后的机制
- 估算部署 70B 模型所需的 GPU 内存

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Learn LLM Inference Engineering step by step - from KV cache, PagedAttention, and continuous batching to vLLM, SGL
> L17: Everything in inference optimization builds on one fact: an LLM generates text one token at a time. Let's understan

## 星数曲线

```mermaid
xychart-beta
    title "amitshekhariitbhu/llm-inference-engineering 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 530 --> 586
    line [534, 536, 537, 540, 542, 544, 545, 550, 554, 555, 563, 568, 570, 571, 572, 574, 576, 578, 580, 581, 582, 582]
```

2026-11-29 534 → 2026-12-28 582（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7f8551419f46` · [字段定义](../../DATASET.md)*
