# microsoft/SynapseML

⭐ 5,264 · Scala · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/SynapseML) · [官网](http://aka.ms/spark) · 组织维护

**面向 Spark 的分布式机器学习 Python/R/Scala 库**

基于 Apache Spark 构建的机器学习库（前身为 MMLSpark），提供文本分析、视觉、异常检测等任务的分布式、可组合 API，与 SparkML/MLLib 共享 API，可嵌入既有 Spark 工作流。支持单机、多节点与弹性伸缩集群训练评估，提供 Python、R、Scala、Java、.NET 多语言接口。安装分为 Python 包装器与 JVM 构件两部分，需按 Spark 3.5/4.0/4.1 与 Scala 2.12/2.13 版本矩阵选择对应的 Maven 坐标，否则会出现 JVM 类缺失错误。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Spark 上分布式训练与评估，支持单机、多节点与弹性集群
- 功能模块覆盖 LightGBM、ONNX 推理、Vowpal Wabbit、Isolation Forest、CyberML、Conditional KNN 等
- 提供 Python、R、Scala、Java、.NET 多语言 API，兼容 SparkML/MLLib 接口
- Spark Serving 可将 Spark 计算以亚毫秒延迟作为 Web 服务提供

## 适用场景

- 在 Spark 集群上大规模训练梯度提升或深度学习模型
- 在 Databricks/Microsoft Fabric/Synapse 笔记本中扩展 SparkML 流水线
- 对大规模数据做异常检测与网络安全相关机器学习分析

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: SynapseML (previously known as MMLSpark) is an open-source library that simplifies the creation of massively scalabl
> L7: With SynapseML, you can build scalable and intelligent systems to solve challenges in domains such as anomaly detect

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SynapseML 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5255 --> 5266
    line [5256, 5257, 5256, 5257, 5260, 5261, 5262, 5263, 5264, 5263, 5265, 5265]
```

2026-11-17 5,256 → 2026-12-16 5,265（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `4d0d6c6638d9` · [字段定义](../../DATASET.md)*
