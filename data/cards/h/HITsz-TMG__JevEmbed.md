# HITsz-TMG/JevEmbed

⭐ 81 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/HITsz-TMG/JevEmbed) · [官网](https://github.com/HITsz-TMG/JevEmbed) · 组织维护 · 中文 README

**面向开发者的嵌入模型决策工具包：合成、微调、推理与评测**

围绕嵌入模型的 Choice/Score/Noul 三类结构化决策提供一站式工具链：监督数据合成（可配置标签配额）、LoRA 微调、本地/HTTP 后端推理、版本化 JSONL 基准评测与浏览器 Playground（模型对比与 Game Lab）。核心安装与 --explain 无需模型权重或服务；决策模型集成需各自兼容的独立环境。官方发布三个基于 JevEmbed-Data（约 160 万题）微调的模型，附带训练超参数与测试集准确率表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖数据合成、LoRA 微调、推理、基准评测与 Playground 的完整工具链
- 支持 14 个嵌入/决策模型配置，含外部 /v1/embeddings 服务作为后端
- 发布 JevEmbed-Data（1.67M 标注题）与三个合并权重 + LoRA 适配器的微调模型
- HTTP 服务接口（/v1/systemone）与 Python API 两种调用方式

## 适用场景

- 为嵌入模型微调合成带标签的决策训练数据
- 在统一基准上对比多个嵌入模型的 Choice/Score/Noul 表现
- 起一个 HTTP 服务对外提供基于嵌入的决策接口
- 在浏览器中交互式探索模型输出与概率分布

## 场景标签

`模型评测` `微调` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L21: **One-Stop Decision Toolkit for Embedding Models: data synthesis, fine-tuning, inference, benchmarking, and interac
> L40: Explore Choice, Score, and Noul decisions in the browser, compare models, inspect JSON results, and try model-contr
> L162: JevEmbed fine-tunes Sentence Transformers encoders on Choice, Score, and Noul supervision, including soft targets.

## 星数曲线

```mermaid
xychart-beta
    title "HITsz-TMG/JevEmbed 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 70 --> 82
    line [72, 71, 78, 80, 79, 80, 81, 81]
```

2026-11-02 72 → 2026-12-05 81（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `65ed3f86fad2` · [字段定义](../../DATASET.md)*
