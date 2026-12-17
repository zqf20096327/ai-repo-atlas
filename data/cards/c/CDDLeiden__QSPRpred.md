# CDDLeiden/QSPRpred

⭐ 98 · Jupyter Notebook · MIT · 推送 2026-12-13 · [GitHub](https://github.com/CDDLeiden/QSPRpred) · [官网](https://cddleiden.github.io/QSPRpred/docs/) · 组织维护

**为研究者提供构建 QSPR/QSAR 定量构效关系模型的 Python 库**

由 Gerard van Westen 计算药物发现小组开发的开源 Python 库，用于构建定量结构-性质/活性关系（QSPR/QSAR）模型。提供统一接口，支持不同类型的分子描述符与多种机器学习算法组合建模；内部主要依赖 RDKit 与 scikit-learn，通过 ml2json 做模型序列化，可与 Papyrus 生物活性数据集互操作，产出的模型兼容同组的 de novo 药物设计包 DrugEx。提供 CLI 供基础场景快速探索，Python API 支持更复杂的工作流；需 Python ≥3.10，深度学习等依赖为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 统一接口组合不同描述符与机器学习算法构建 QSPR/QSAR 模型
- CLI 与 Python API 双入口，附带 Jupyter notebook 教程
- 与 Papyrus 数据集互操作、模型兼容 DrugEx
- 通过 ml2json 进行模型保存与加载

## 适用场景

- 为化合物数据集训练性质/活性预测模型
- 用 Papyrus 收集的生物活性数据做建模
- 将训练好的 QSAR 模型接入 DrugEx 做从头药物设计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: QSPRpred is open-source software libary for building **Quantitative Structure Property/Activity
> L9: Discovery group. It provides a unified interface for building QSPR models based on
> L10: different types of descriptors and machine learning algorithms. We developed this

## 星数曲线

```mermaid
xychart-beta
    title "CDDLeiden/QSPRpred 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-12-17"]
    y-axis "stars" 96 --> 99
    line [97, 98, 98]
```

2026-11-18 97 → 2026-12-17 98（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1f90a71c8be7` · [字段定义](../../DATASET.md)*
