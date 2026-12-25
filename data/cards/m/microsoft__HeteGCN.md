# microsoft/HeteGCN

⭐ 10 · Python · MIT · 推送 2026-10-07 · [GitHub](https://github.com/microsoft/HeteGCN) · 组织维护

**论文配套代码：异质图卷积网络做文本分类**

微软发布的 WSDM 2021 论文 HeteGCN 的源码仓库，实现面向文本分类的异质图卷积网络：将文档与特征建模为异质图，逐层组合 FF/NF/FN 三类层构成任意 HeteGCN 路径，融合学习到的嵌入。README 称该设计减少模型参数量，支持小标注样本场景下的训练。仓库提供 bash 脚本复现论文结果，通过 requirements.txt 安装依赖、脚本下载数据集、train.py 启动训练。面向复现该论文或研究图方法文本分类的科研人员。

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

- 支持由 FF、NF、FN 层组合的任意 HeteGCN 路径
- 提供 bash 脚本与代码-论文结果对照表用于复现
- 附 bibtex 引用信息与论文摘要

## 适用场景

- 复现 WSDM 2021 论文中的文本分类实验结果
- 研究异质图卷积网络在文本分类上的用法
- 在小标注样本场景下训练图卷积文本分类模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the source code for our WSDM (Web Search and Data Mining) 2021 paper.
> L17: We consider the problem of learning efficient and inductive graph convolutional networks for text classification wi
> L28: This code supports constructing arbitraty HeteGCN paths consisting of layers [FF, NF, FN]. The layers should be com

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/HeteGCN 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `479e75165aaf` · [字段定义](../../DATASET.md)*
