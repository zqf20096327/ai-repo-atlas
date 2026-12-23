# awslabs/graphstorm

⭐ 462 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/awslabs/graphstorm) · 组织维护

**面向ML科学家的十亿级图机器学习框架**

面向企业级图的图机器学习框架，简化在十亿节点/边规模图上开发与部署 GML 模型。内置模型集合可用单条命令训练无需写代码；提供大量配置项自定义模型实现与训练管线；另有编程接口以分布式方式训练用户自定义模型。依赖 PyTorch 1.13+、DGL 1.0+、transformers 4.3.0+、Python 3.8+；训练推理支持 CPU 或 NVIDIA GPU；分布式训练推荐 Amazon SageMaker AI。README 提供 OGB arxiv 节点分类与链接预测快速上手示例。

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

- 单命令 GML 模型训练与推理
- 支持十亿级节点/边的分布式训练与推理
- 内置 GML 模型集合，并提供自定义模型分布式训练接口
- 开箱即用的 AWS 集成（SageMaker）

## 适用场景

- 在十亿级工业图上训练 GNN 做节点分类
- 训练 RGCN 模型进行链接预测
- 生成节点嵌入用于相似度查询

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: GraphStorm is an enterprise-grade graph machine learning (GML) framework designed for scalability and ease of use.
> L21: - Distributed training/inference on industry-scale graphs (billions of nodes/edges)
> L129: title = {GraphStorm: All-in-one Graph Machine Learning Framework for Industry Applications},

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/graphstorm 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-22", "2026-12-23"]
    y-axis "stars" 458 --> 463
    line [459, 460, 461, 462, 462]
```

2026-11-24 459 → 2026-12-23 462（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4f0eeaa3549c` · [字段定义](../../DATASET.md)*
