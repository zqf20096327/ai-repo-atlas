# awslabs/graphstorm

⭐ 461 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/awslabs/graphstorm) · 组织维护

**为ML科研者训练十亿级图机器学习模型的框架**

面向大规模图的图机器学习框架，简化在数十亿节点/边的图上开发与部署 GML 模型。提供内置模型集合，单条命令即可训练而无需写代码；通过大量配置项自定义模型实现与训练流水线；也提供编程接口以分布式方式训练自定义模型。安装需 Python 3.8+、PyTorch 1.13+、DGL 1.0+、transformers 4.3.0+；分布式训练推荐使用 Amazon SageMaker AI。支持 CPU 或 NVIDIA GPU。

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

- 单命令完成 GML 模型训练与推理，无需写代码
- 支持在十亿级节点/边的图上分布式训练与推理
- 提供内置 GML 模型集合与自定义模型的分布式训练接口
- 与 AWS（SageMaker）开箱即用集成

## 适用场景

- 对论文引用网络等大图做节点分类
- 预测图中边关系（如 author-writes-paper 的链接预测）
- 生成节点嵌入用于节点相似度查询
- 在 SageMaker 上做分布式 GNN 训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: GraphStorm is an enterprise-grade graph machine learning (GML) framework designed for scalability and ease of use.
> L12: GraphStorm provides a collection of built-in GML models and users can train a GML model
> L21: - Distributed training/inference on industry-scale graphs (billions of nodes/edges)

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/graphstorm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-19"]
    y-axis "stars" 457 --> 462
    line [458, 459, 460, 461, 461]
```

2026-11-20 458 → 2026-12-19 461（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b937925dc108` · [字段定义](../../DATASET.md)*
