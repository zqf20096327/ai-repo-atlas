# JohnSnowLabs/spark-nlp

⭐ 4,166 · Scala · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/JohnSnowLabs/spark-nlp) · [官网](https://sparknlp.org/) · 组织维护

**基于 Apache Spark 的分布式 NLP 与 LLM 处理库**

构建在 Apache Spark 之上的 NLP 库，为机器学习流水线提供分布式环境下的文本标注能力。附带 100000+ 预训练流水线与模型，覆盖 200+ 种语言，任务包括分词、词性标注、命名实体识别、情感分析、机器翻译、摘要、问答、文本生成、语音识别等。支持从 TensorFlow、ONNX、OpenVINO、Llama.cpp (GGUF) 导入模型，面向 Python、R 及 JVM 生态（Java/Scala/Kotlin）。运行依赖 Java 8/11/17 与 Apache Spark，可在 Databricks、EMR 等平台使用，也支持完全离线运行。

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
- 支持从 TensorFlow/ONNX/OpenVINO/Llama.cpp (GGUF) 导入模型
- 同时面向 Python、R 与 JVM（Java/Scala/Kotlin）生态
- 支持离线运行与 S3 集成

## 适用场景

- 在 Spark 集群上分布式处理大规模文本标注任务
- 在 Databricks 或 EMR 上运行 NLP 流水线
- 在 JVM 项目中调用预训练 NLP 模型
- 离线环境下使用预训练模型做推理

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L20: Spark NLP is a state-of-the-art Natural Language Processing library built on top of Apache Spark. It provides **sim
> L23: It also offers tasks such as **Tokenization**, **Word Segmentation**, **Part-of-Speech Tagging**, Word and Sentence
> L25: **Spark NLP** is the only open-source NLP library in **production** that offers state-of-the-art transformers such 

## 星数曲线

```mermaid
xychart-beta
    title "JohnSnowLabs/spark-nlp 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 4158 --> 4167
    line [4159, 4160, 4161, 4162, 4164, 4165, 4164, 4166, 4165, 4166, 4166]
```

2026-12-04 4,159 → 2027-01-02 4,166（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dab7bfa06617` · [字段定义](../../DATASET.md)*
