# HITsz-TMG/JevEmbed

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/HITsz-TMG/JevEmbed) · [官网](https://github.com/HITsz-TMG/JevEmbed) · 组织维护 · 中文 README

**嵌入模型决策工具箱：合成数据、微调、推理与评测**

面向嵌入模型的一站式决策工具包，围绕 Choice、Score、Noul 三类决策请求提供数据合成、LoRA 微调、推理、HTTP 服务与基准评测。支持本地加载 Hugging Face 权重的多种嵌入模型，也可接入外部 /v1/embeddings 服务作为后端；附带浏览器 Playground 用于模型对比与交互探索。Python 3.10–3.12 运行，核心功能无需模型库，模型权重首次推理时自动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Choice/Score/Noul 三类决策 API，支持 CLI、Python API 与 HTTP 服务三种调用方式
- 内置 15 个嵌入/决策模型的配置与统一评测，支持多模型 JSONL 基准对比
- 提供 LoRA 微调与可恢复的数据合成流程，配套 605 万标注样本的 JevEmbed-Data 数据集
- 浏览器 Playground 支持模型对比、图像上传与 Game Lab 交互

## 适用场景

- 为嵌入模型合成 Choice/Score/Noul 训练数据并做 LoRA 微调
- 在统一基准上评测对比多个嵌入模型的决策准确率
- 本地起 HTTP 服务对外提供嵌入决策接口

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L21: **One-Stop Decision Toolkit for Embedding Models: data synthesis, fine-tuning, inference, benchmarking, and interac
> L167: JevEmbed fine-tunes Sentence Transformers encoders on Choice, Score, and Noul supervision, including soft targets.

## 星数曲线

```mermaid
xychart-beta
    title "HITsz-TMG/JevEmbed 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-22"]
    y-axis "stars" 78 --> 84
    line [79, 80, 81, 82, 83, 83]
```

2026-11-23 79 → 2026-12-22 83（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5fc081c114d1` · [字段定义](../../DATASET.md)*
