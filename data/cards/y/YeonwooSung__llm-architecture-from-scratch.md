# YeonwooSung/llm-architecture-from-scratch

⭐ 738 · Python · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/YeonwooSung/llm-architecture-from-scratch) · 个人维护

**用 PyTorch 从零实现主流 LLM 架构的教学仓库**

面向希望理解现代 LLM 内部结构的读者，用 PyTorch 从零实现多种主流模型的架构代码。已收录 20 余个模型架构的实现，覆盖 GPT-2、Llama3/4、Qwen3、DeepSeek v3/v3.2、Gemma 3、Kimi K2、Grok 2.5 等，每个条目标注模型规模、模态、归一化方式、位置编码、注意力机制与是否使用 MoE，并列出正在实现中的模型。仓库为教学性质，不提供模型推理服务或安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 余个主流模型架构的 PyTorch 从零实现
- 每个架构标注规模、归一化、位置编码、注意力类型与 MoE
- 覆盖 MLA、GQA、滑动窗口注意力、YaRN RoPE 等机制
- 持续更新中的实现清单（Nemotron、GLM-4.7、Kimi K2.5 等）

## 适用场景

- 学习 Transformer 变体的具体实现细节
- 对照理解 MoE 与 MLA 等架构差异
- 课程或自学中参考模型架构代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementing LLM architectures from scratch for deep understanding of modern LLM architectures.
> L7: ## Implemented

## 星数曲线

```mermaid
xychart-beta
    title "YeonwooSung/llm-architecture-from-scratch 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 727 --> 867
    line [856, 764, 751, 750, 749, 747, 748, 746, 745, 743, 742, 741, 740, 739, 738]
```

2026-11-19 856 → 2026-12-18 738（-118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cd14c05651dd` · [字段定义](../../DATASET.md)*
