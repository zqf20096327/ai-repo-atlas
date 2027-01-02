# awslabs/graphstorm

⭐ 462 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/awslabs/graphstorm) · 组织维护

**为 ML/数据科学家在十亿级图上训练部署图机器学习模型**

面向工业级图的图机器学习（GML）框架，支持数十亿节点/边的建模。提供内置 GML 模型集合，可用单条命令完成训练与推理而无需写代码；同时提供大量配置项定制模型实现与训练流程，并开放编程接口以分布式方式训练自定义模型。兼容 Python 3.8+，依赖 PyTorch 1.13+、DGL 1.0+、transformers 4.3.0+；README 注明 DGL 官方 wheel 索引已不可用，用户需自行获取匹配的 DGL 构建。支持 CPU 或 NVIDIA GPU，推荐配合 Amazon SageMaker AI 做分布式训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令完成 GML 模型训练与推理
- 支持十亿级节点/边图的分布式训练与推理
- 提供内置模型集合与自定义模型编程接口
- 开箱即用的 AWS 集成

## 适用场景

- 在工业级大图上做节点分类或链接预测
- 不写代码、用单条命令训练 GNN 模型
- 用 SageMaker 起分布式 GNN 训练集群
- 生成节点嵌入用于相似度查询

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: GraphStorm is an enterprise-grade graph machine learning (GML) framework designed for scalability and ease of use.
> L12: GraphStorm provides a collection of built-in GML models and users can train a GML model
> L21: - Distributed training/inference on industry-scale graphs (billions of nodes/edges)

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/graphstorm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-02"]
    y-axis "stars" 460 --> 463
    line [461, 462, 462]
```

2026-12-03 461 → 2027-01-02 462（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4fd335ae864e` · [字段定义](../../DATASET.md)*
