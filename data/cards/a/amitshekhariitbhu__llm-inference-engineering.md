# amitshekhariitbhu/llm-inference-engineering

⭐ 580 · Markdown · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/amitshekhariitbhu/llm-inference-engineering) · [官网](https://outcomeschool.com/program/ai-and-machine-learning) · 个人维护

**按主题组织的 LLM 推理工程系列教程（博客+视频）**

由 Outcome School 创始人 Amit Shekhar 维护的 LLM 推理工程学习清单，按三部分组织：基础（自回归模型、Prefill/Decode 两阶段、Prefill-Decode 分离部署）、内存与注意力优化（KV Cache 及压缩、GPU 显存计算、Paged Attention、Flash Attention、GQA/MLA）、吞吐与延迟（Continuous Batching、Speculative Decoding、Medusa、EAGLE、N-gram 投机）。每篇以博客形式链接，注明后续会持续新增主题与视频，不包含代码工程或安装步骤。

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

- 覆盖 KV Cache、Paged Attention、Flash Attention、GQA/MLA 等注意力与显存主题
- 覆盖 Continuous Batching、Speculative Decoding、Medusa、EAGLE、N-gram 投机等吞吐优化主题
- 系列以博客链接为主，声明会持续扩充新主题与视频

## 适用场景

- 系统学习 LLM 推理优化的核心概念（KV Cache、Prefill/Decode）
- 在部署推理服务前了解 batching、投机解码等加速技术
- 查阅 GPU 显存估算方法（如 70B 模型显存计算）

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: # LLM Inference Engineering
> L5: **Learn LLM Inference Engineering step by step - from KV cache, PagedAttention, and continuous batching to vLLM, SGL
> L17: In this blog, we will learn about Autoregressive Models, the family of models that generate one piece at a time by 

## 星数曲线

```mermaid
xychart-beta
    title "amitshekhariitbhu/llm-inference-engineering 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 521 --> 585
    line [526, 529, 533, 534, 536, 537, 540, 542, 544, 545, 550, 554, 555, 563, 568, 570, 571, 572, 574, 576, 578, 580]
```

2026-11-25 526 → 2026-12-24 580（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eb7f3622358a` · [字段定义](../../DATASET.md)*
