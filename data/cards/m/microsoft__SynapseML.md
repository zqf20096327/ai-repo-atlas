# microsoft/SynapseML

⭐ 5,264 · Scala · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/SynapseML) · [官网](http://aka.ms/spark) · 组织维护

**面向 Spark 的分布式机器学习算法 Python 库**

基于 Apache Spark 构建的机器学习库（前身为 MMLSpark），为文本分析、视觉、异常检测等任务提供可组合的分布式 API，API 与 SparkML/MLLib 一致，可嵌入现有 Spark 工作流。支持单机、多节点与弹性伸缩集群训练，提供 Python、R、Scala、Java 四种语言接口。安装分两部分：语言封装包（PyPI）与 Spark 加载的 JVM 工件（Maven），二者版本与 Spark/Scala 运行时需匹配，否则会出现 JVM 类缺失错误。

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

- 提供文本分析、视觉、异常检测等分布式 ML 任务的 Spark API
- 支持 LightGBM、ONNX 推理、Vowpal Wabbit、Isolation Forest 等组件
- 可用 Python、R、Scala、Java 调用，兼容 Spark 3.5/4.0/4.1 运行时
- 支持 Databricks、Synapse、Fabric、EMR 等平台的安装路径

## 适用场景

- 在 Spark 集群上训练和评估大规模机器学习模型
- 在现有 SparkML 工作流中加入 LightGBM 或 ONNX 推理
- 将 Spark 计算以 Web 服务形式低延迟提供

## 场景标签

`MLOps` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: SynapseML (previously known as MMLSpark) is an open-source library that simplifies the creation of massively scalabl
> L7: With SynapseML, you can build scalable and intelligent systems to solve challenges in domains such as anomaly detect

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SynapseML 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5255 --> 5266
    line [5257, 5256, 5257, 5260, 5261, 5262, 5263, 5264, 5263, 5265, 5264, 5264]
```

2026-11-19 5,257 → 2026-12-18 5,264（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d0074ebf21f5` · [字段定义](../../DATASET.md)*
