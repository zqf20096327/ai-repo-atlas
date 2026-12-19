# pyg-team/pytorch_geometric

⭐ 24,192 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pyg-team/pytorch_geometric) · [官网](https://pyg.org) · 组织维护

**基于 PyTorch 的图神经网络库，面向科研人员训练 GNN**

PyTorch Geometric（PyG）是构建于 PyTorch 之上的库，用于为结构化数据相关的应用编写和训练图神经网络（GNN）。它汇集多篇论文的图与非规则结构深度学习方法，提供小图批量加载器、多 GPU、torch.compile、DataPipe 支持、常见基准数据集接口与变换，覆盖任意图、3D 网格与点云学习。架构分层为 engine/storage/operators/models，GNN 层经 nn.MessagePassing 接口实现。面向机器学习研究者及首次使用 ML 工具包的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 12.3 天,年发版 2,424 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:pypi 包 `torch_geometric` 月下载 960,240

## 能力要点

- 通过 nn.MessagePassing 接口实现大量 GNN 层（GCNConv、GATConv、SAGEConv 等）
- 支持大规模图学习：百万节点可扩展 GNN、动态图、异构图
- mini-batch 加载器、多 GPU、torch.compile 与 DataPipe 支持
- 内置常见基准数据集与创建自定义数据集的接口

## 适用场景

- 在引用图等图结构数据上训练图神经网络做分类预测
- 对 3D 网格或点云做深度学习
- 在百万节点的大图上训练可扩展 GNN
- 扩展现有模型实现自定义 GNN 架构做研究

## 场景标签

 · 领域:机器学习/深度学习（图数据）

## 证据(README 行号)

> L13: **PyG** *(PyTorch Geometric)* is a library built upon PyTorch to easily write and train Graph Neural Networks (GNNs
> L15: It consists of various methods for deep learning on graphs and other irregular structures, also known as *geometric
> L94: All Graph Neural Network layers are implemented via the **`nn.MessagePassing`** interface.

## 星数曲线

```mermaid
xychart-beta
    title "pyg-team/pytorch_geometric 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24144 --> 24196
    line [24148, 24149, 24151, 24149, 24155, 24157, 24159, 24163, 24162, 24161, 24164, 24169, 24172, 24171, 24176, 24179, 24178, 24180, 24183, 24187, 24190, 24192]
```

2026-11-20 24,148 → 2026-12-19 24,192（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f85624cc0471` · [字段定义](../../DATASET.md)*
