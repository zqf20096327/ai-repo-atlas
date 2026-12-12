# microsoft/SynapseML

⭐ 5,263 · Scala · MIT · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/SynapseML) · [官网](http://aka.ms/spark) · 组织维护

**构建在 Apache Spark 上的分布式机器学习 Python 库**

SynapseML（前身为 MMLSpark）是简化大规模可扩展机器学习管道构建的开源库，提供文本分析、视觉、异常检测等任务的组合式分布式 API，与 SparkML/MLLib 共享 API，可嵌入现有 Spark 工作流。支持单机、多节点与弹性伸缩集群训练，跨 Python、R、Scala、Java、.NET 使用。安装分语言包装器与 JVM 构件两部分，需按 Spark/Scala 版本选择匹配的 Maven 坐标，并提供 Microsoft Fabric、Synapse、Databricks、pip、Spark Submit、SBT 等多种安装路径。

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

- 基于 Apache Spark 的分布式 ML 管道 API，兼容 SparkML/MLLib
- 功能覆盖 LightGBM、ONNX 推理、Vowpal Wabbit、Isolation Forest、CyberML、Spark Serving 等
- 跨 Python、R、Scala、Java、.NET 多语言可用
- 支持单节点到弹性伸缩集群的训练与评估

## 适用场景

- 在 Spark 集群上分布式训练文本分析、视觉、异常检测模型
- 在 Databricks/Fabric/Synapse 笔记本中直接使用 ML 算法
- 将 LightGBM 或 ONNX 推理嵌入现有 Spark 工作流
- 以微服务形式通过 Spark Serving 提供计算服务

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: SynapseML (previously known as MMLSpark) is an open-source library that simplifies the creation of massively scalabl
> L7: With SynapseML, you can build scalable and intelligent systems to solve challenges in domains such as anomaly detect
> L50: SynapseML installation has two parts: the language wrapper and the JVM

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SynapseML 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5254 --> 5265
    line [5255, 5256, 5257, 5256, 5257, 5260, 5261, 5262, 5263, 5264, 5263, 5263]
```

2026-11-13 5,255 → 2026-12-12 5,263（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1be76600ab72` · [字段定义](../../DATASET.md)*
