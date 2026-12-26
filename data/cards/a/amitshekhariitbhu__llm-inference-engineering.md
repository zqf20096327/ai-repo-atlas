# amitshekhariitbhu/llm-inference-engineering

⭐ 581 · Markdown · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/amitshekhariitbhu/llm-inference-engineering) · [官网](https://outcomeschool.com/program/ai-and-machine-learning) · 个人维护

**LLM 推理工程系列教程：讲解 KV cache、PagedAttention 等优化技术**

由 Outcome School 创始人 Amit Shekhar 维护的 LLM 推理工程学习系列，以博客和视频形式按主题逐步讲解推理优化：自回归生成循环、Prefill 与 Decode 两阶段、Prefill-Decode 分离部署、KV Cache 及其压缩、GPU 显存占用计算（含 70B 模型显存估算与 Python 计算器）、Paged Attention、Flash Attention、GQA/MLA 注意力变体、Continuous Batching、Speculative Decoding 及 Medusa/EAGLE/N-gram 等推测解码方法。系列声明将持续扩充新主题。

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

- 按 Part 1-3 组织：基础、显存与注意力优化、吞吐与延迟
- 覆盖 KV Cache 压缩四种方法与显存计算公式 VRAM = weights + KV cache + overhead
- 讲解 Paged Attention、Flash Attention、GQA/MQA/MLA 注意力机制
- 推测解码专题含 Medusa、EAGLE、N-gram Speculation

## 适用场景

- 系统学习 LLM 推理优化的核心概念与技术
- 估算大模型部署所需的 GPU 显存
- 理解推理服务框架背后的调度与注意力机制原理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: # LLM Inference Engineering
> L13: **Note: This series will continue to grow as I write more blogs and create more videos on new topics. Keep learning

## 星数曲线

```mermaid
xychart-beta
    title "amitshekhariitbhu/llm-inference-engineering 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 524 --> 586
    line [529, 533, 534, 536, 537, 540, 542, 544, 545, 550, 554, 555, 563, 568, 570, 571, 572, 574, 576, 578, 580, 581]
```

2026-11-27 529 → 2026-12-26 581（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `14b13a2e127a` · [字段定义](../../DATASET.md)*
