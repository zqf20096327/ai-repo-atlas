# punit-naik/MLHadoop

⭐ 58 · Java · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/punit-naik/MLHadoop) · 个人维护

**用 Hadoop MapReduce 从零实现的分布式机器学习算法集**

以 Java/Maven 多模块工程提供的 14 个 Hadoop MapReduce 项目，不依赖任何机器学习包，从零实现线性/逻辑回归、K-Means、KNN、ID3 决策树、朴素贝叶斯、协同过滤推荐、频繁项集挖掘、图互友计算及矩阵分解等算法。构建目标为 Java 8+ 字节码、Apache Hadoop 3.4.3，也可在 Hadoop 2.10.2 独立 tarball 上运行；支持 JUnit 测试、Docker 多节点集群验证以及 Eclipse/HDT 本地执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个从零实现的 MapReduce 算法模块（回归/分类/聚类/挖掘/图计算）
- JUnit 集成测试基于 LocalJobRunner，含多 split 场景
- 提供 Docker 多节点 HDFS+YARN 集群脚本与冒烟测试
- 支持 Eclipse HDT 本地 profile 与 Hadoop 2.10.2 tarball 两种运行方式

## 适用场景

- 在 Hadoop 集群上运行回归、聚类、分类等批处理训练任务
- 学习 MapReduce 机器学习算法的分布式实现方式
- 在多节点 HDFS+YARN 环境中验证作业执行

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Machine learning, graph, mining, and data-processing algorithms implemented from scratch using **Apache Hadoop MapRe
> L13: |`LinearRegression_MapReduce`|Regression|Iterative exact batch gradient descent linear regression|

## 星数曲线

```mermaid
xychart-beta
    title "punit-naik/MLHadoop 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-03 58 → 2027-01-02 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `be0dd5eb4973` · [字段定义](../../DATASET.md)*
