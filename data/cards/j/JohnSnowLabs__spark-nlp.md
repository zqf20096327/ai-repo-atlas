# JohnSnowLabs/spark-nlp

⭐ 4,165 · Scala · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/JohnSnowLabs/spark-nlp) · [官网](https://sparknlp.org/) · 组织维护

**基于 Apache Spark 的分布式 NLP 与 LLM 处理库**

构建在 Apache Spark 之上的 NLP 库，提供分布式环境下可扩展的文本标注与机器学习流水线。内置 100000+ 预训练流水线与模型，覆盖 200+ 语言的分词、词性标注、命名实体识别、机器翻译、摘要、问答、文本生成、图像分类与语音识别等任务。支持从 TensorFlow、ONNX、OpenVINO、Llama.cpp (GGUF) 导入模型，提供 Python、R 及 JVM（Java/Scala/Kotlin）接口，兼容 Databricks、EMR 等平台，可完全离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100000+ 预训练流水线与模型，覆盖 200+ 种语言
- 支持从 TensorFlow/ONNX/OpenVINO/Llama.cpp(GGUF) 导入模型
- 提供 Python/R 与 JVM（Java/Scala/Kotlin）多语言接口
- 提供 CPU、GPU、AArch64 与 Apple Silicon 多种发行包

## 适用场景

- 在 Spark 集群上分布式运行命名实体识别、情感分析等 NLP 流水线
- 在 Databricks 或 Amazon EMR 环境中集成预训练 NLP 模型
- 用 JVM 语言（Java/Scala/Kotlin）构建文本处理应用
- 离线环境下使用预训练模型与流水线

## 场景标签

 · 领域:自然语言处理/机器学习库

## 证据(README 行号)

> L20: Spark NLP is a state-of-the-art Natural Language Processing library built on top of Apache Spark. It provides **sim
> L23: It also offers tasks such as **Tokenization**, **Word Segmentation**, **Part-of-Speech Tagging**, Word and Sentence
> L25: **Spark NLP** is the only open-source NLP library in **production** that offers state-of-the-art transformers such 

## 星数曲线

```mermaid
xychart-beta
    title "JohnSnowLabs/spark-nlp 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4158 --> 4166
    line [4163, 4164, 4163, 4162, 4161, 4160, 4159, 4160, 4161, 4162, 4164, 4165, 4165]
```

2026-11-13 4,163 → 2026-12-12 4,165（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7aeb7219021c` · [字段定义](../../DATASET.md)*
