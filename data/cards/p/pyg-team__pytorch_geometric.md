# pyg-team/pytorch_geometric

⭐ 24,206 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pyg-team/pytorch_geometric) · [官网](https://pyg.org) · 组织维护

**给研究者和开发者的 PyTorch 图神经网络训练库**

PyG 是构建在 PyTorch 之上的库，用于编写和训练面向结构化数据的图神经网络（GNN），覆盖几何深度学习方法。提供消息传递 API（nn.MessagePassing）实现的大量 GNN 层（GCN、GAT、SAGE、GIN 等论文实现）、图池化层、小型与巨型图的 mini-batch 加载器、多 GPU 支持、torch.compile 与 DataPipe 支持、常用基准数据集接口及面向图与 3D 网格/点云的变换。面向 ML 研究者与首次使用 ML 工具包的用户。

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

- 基于 nn.MessagePassing 接口实现大量已发表论文的 GNN 层
- 支持大规模图：百万节点图的可扩展训练、动态图、异构图
- 提供 mini-batch 加载器、多 GPU 支持、torch.compile 与 DataPipe 支持
- 内置常用基准数据集接口及 3D 网格/点云变换

## 适用场景

- 在引文网络等图结构数据上训练节点分类模型
- 扩展或自定义 GNN 层开展研究
- 在 3D 点云/网格上做深度学习
- 在大规模图数据集上做采样训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L13: **PyG** *(PyTorch Geometric)* is a library built upon PyTorch to easily write and train Graph Neural Networks (GNNs
> L24: Whether you are a machine learning researcher or first-time user of machine learning toolkits, here are some reason

## 星数曲线

```mermaid
xychart-beta
    title "pyg-team/pytorch_geometric 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24157 --> 24210
    line [24162, 24161, 24164, 24169, 24172, 24171, 24176, 24179, 24178, 24180, 24183, 24187, 24190, 24192, 24191, 24195, 24198, 24195, 24197, 24198, 24200, 24202, 24206, 24206]
```

2026-12-03 24,162 → 2027-01-02 24,206（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4f3f4df454f0` · [字段定义](../../DATASET.md)*
