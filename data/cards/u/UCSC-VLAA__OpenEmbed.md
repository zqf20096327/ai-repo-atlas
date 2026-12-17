# UCSC-VLAA/OpenEmbed

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/UCSC-VLAA/OpenEmbed) · [官网](https://ucsc-vlaa.github.io/OpenEmbed/) · 组织维护

**面向检索开发者的多模态嵌入模型（0.8B–9B，开源数据与权重）**

UCSC 团队发布的 4 个多模态嵌入模型，将文本、图像、文档页与图文组合嵌入同一向量空间，规模 0.8B/2B/4B/9B，从 Qwen3.5 基座两阶段训练（对比学习 + 去耦蒸馏）。发布内容含 51M 训练对（109 个数据集、逐条溯源）、缓存教师嵌入、训练代码与配方及权重。推理经 sentence-transformers 或 transformers 使用，也可用 vLLM 起嵌入服务；训练栈基于 JAX/Flax，发布实验在 TPU v5p 上运行，权重许可为 CC BY-NC 4.0（代码 Apache 2.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将文本、图像、文档页与图文组合嵌入同一空间，四个规模可选
- 开源后训练全流程：51M 训练对（逐条溯源）、教师嵌入、代码与配方
- sentence-transformers/transformers 直接加载，无需远程代码；vLLM 服务示例
- 提供 MMEB-V2/MTEB 评测复现脚本

## 适用场景

- 为文档检索与 RAG 生成多模态嵌入
- 图文跨模态搜索（标题找图、问题找文档页）
- 复现训练配方或在自有数据上微调嵌入模型

## 场景标签

`多模态` `微调` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: OpenEmbed embeds text, images, document pages, and image-text combinations into one space. The models, at 0.8B, 2B,
> L91: from sentence_transformers import SentenceTransformer
> L107:  vLLM serving

## 星数曲线

```mermaid
xychart-beta
    title "UCSC-VLAA/OpenEmbed 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 40 --> 71
    line [42, 53, 54, 58, 63, 64, 65, 66, 67, 68, 69]
```

2026-12-04 42 → 2026-12-17 69（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `47982168ebe6` · [字段定义](../../DATASET.md)*
