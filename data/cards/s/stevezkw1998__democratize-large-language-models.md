# stevezkw1998/democratize-large-language-models

⭐ 52 · 推送 2026-12-21 · [GitHub](https://github.com/stevezkw1998/democratize-large-language-models) · 个人维护

**LLM 与 ViT 的可视化速查图集（4 张）**

四张可视化 cheat sheets，分别覆盖：decoder-only Transformer 从 tokenization 到 next-token 预测的流程；multi-head attention 中 Q/K/V 投影、causal mask 与 KV cache 机制；Token Choice / Expert Choice / DeepSeekMoE 共享专家等 MoE 路由策略对比；ViT 将图像 patch 转为 token 的编码流程及 CLIP、Qwen2.5-VL 多模态结构。每张图提供全尺寸 PNG 查看，末尾附四篇原始论文的延伸阅读链接。无安装与运行步骤，面向想理解 LLM 原理的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Transformer 前向流程图：tokenization→embedding→causal blocks→softmax
- 自注意力可视化：Q/K/V 投影、causal mask 与 KV cache 推理复用
- MoE 路由策略对比：Token Choice / Expert Choice / DeepSeekMoE 共享专家
- ViT 图像 patch→token 编码流程及 CLIP、Qwen2.5-VL 多模态示意

## 适用场景

- 学习 Transformer 与自注意力的工作原理
- 理解 KV cache 在推理时的作用
- 比较不同 MoE 路由策略的取舍
- 了解 ViT 如何将图像转为 token 序列

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Four visual cheat sheets for large language models (LLMs) and Vision Transformers (ViT). The “rocket science” behind
> L5: Start with the Transformer cheatsheet to follow a prompt through an LLM. Then explore the self-attention visualizati
> L11: Transformer cheat sheet tracing tokenization, embeddings, Transformer blocks, and next-token probabilities

## 星数曲线

```mermaid
xychart-beta
    title "stevezkw1998/democratize-large-language-models 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-21 52 → 2026-12-25 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `87231e4a68fe` · [字段定义](../../DATASET.md)*
