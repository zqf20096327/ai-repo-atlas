# microsoft/SynapseML

⭐ 5,266 · Scala · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/SynapseML) · [官网](http://aka.ms/spark) · 组织维护

**基于 Spark 的分布式机器学习 Python/R/Scala/Java 库**

基于 Apache Spark 的分布式机器学习库（前身为 MMLSpark），提供与 SparkML/MLLib 相同 API 风格的可组合分布式接口，覆盖文本分析、计算机视觉、异常检测、深度学习等任务。安装分语言封装层与 JVM 构件两部分，需按 Spark/Scala 版本选择对应 Maven 坐标；支持 PyPI、Maven/SBT、Spark Submit --packages 及 Microsoft Fabric/Synapse/Databricks 等平台。提供 LightGBM、ONNX 推理、Vowpal Wabbit、Isolation Forest、CyberML、Spark Serving 等模块，可在单机与多节点集群上训练和评估模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Apache Spark 的分布式 ML 管线 API，兼容 SparkML/MLLib
- 集成 LightGBM、ONNX 分布式推理、Vowpal Wabbit、Isolation Forest 等模块
- 支持 Python、R、Scala、Java 四种语言接入
- Spark Serving 可将任意 Spark 计算发布为 Web 服务

## 适用场景

- 在 Spark 集群上大规模训练文本分析与视觉模型
- 对海量数据执行分布式异常检测（Isolation Forest）
- 在 Databricks/Synapse/Fabric 笔记本中扩展 SparkML 工作流
- 通过 ONNX on Spark 在集群上做硬件加速模型推理

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: SynapseML (previously known as MMLSpark) is an open-source library that simplifies the creation of massively scalabl
> L7: With SynapseML, you can build scalable and intelligent systems to solve challenges in domains such as anomaly detect
> L36: |**Vowpal Wabbit on Spark**|**The Cognitive Services for Big Data**|**LightGBM on Spark**|**Spark Serving**|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SynapseML 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5259 --> 5267
    line [5260, 5261, 5262, 5263, 5264, 5263, 5265, 5264, 5265, 5266, 5266]
```

2026-11-27 5,260 → 2026-12-26 5,266（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aeea0cace024` · [字段定义](../../DATASET.md)*
