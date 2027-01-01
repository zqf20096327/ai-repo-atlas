# UCSC-VLAA/OpenEmbed

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/UCSC-VLAA/OpenEmbed) · [官网](https://ucsc-vlaa.github.io/OpenEmbed/) · 组织维护

**面向研究者的开源多模态嵌入模型（0.8B–9B），附完整训练数据与代码**

UCSC 等机构发布的嵌入模型系列，将文本、图像、文档页和图文组合嵌入到统一向量空间，用于检索类任务。提供 0.8B/2B/4B/9B 四个规格，从 Qwen3.5 基座经两阶段后训练得到，并公开 51M 训练对、教师嵌入缓存、训练代码与配方。推理路径支持 sentence-transformers、原生 Transformers 与 vLLM serving；训练基于 Jax/Flax，需 TPU v5p 集群。代码 Apache 2.0，权重为 CC BY-NC 4.0。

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

- 文本、图像、文档页与图文组合统一嵌入，四个规模（0.8B/2B/4B/9B）
- 完整开放后训练材料：51M 对、教师嵌入缓存、训练代码与配方
- vLLM serving 暴露 OpenAI 风格 /v1/embeddings 接口，无需远程代码
- 提供 MMEB-V2、MTEB 评测脚本一键复现

## 适用场景

- 为图像和视觉文档检索生成嵌入向量
- 基于 RAG 场景做多模态文档检索
- 复现训练流程或在其配方基础上继续训练
- 在 MMEB-V2/MTEB 上评测嵌入模型

## 场景标签

`多模态` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: OpenEmbed embeds text, images, document pages, and image-text combinations into one space. The models, at 0.8B, 2B,
> L85: pip install torch torchvision "transformers>=5.15.0" "sentence-transformers>=5.7.0"
> L147: **Requirements.** TPU v5p: the released runs used v5p-64 (8 hosts) and v5p-128 (16 hosts) slices, and each recipe

## 星数曲线

```mermaid
xychart-beta
    title "UCSC-VLAA/OpenEmbed 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 76
    line [42, 53, 54, 58, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 73]
```

2026-12-04 42 → 2027-01-01 73（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3cf847faaa2a` · [字段定义](../../DATASET.md)*
