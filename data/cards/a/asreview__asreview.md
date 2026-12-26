# asreview/asreview

⭐ 1,108 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/asreview/asreview) · [官网](https://asreview.ai) · 组织维护

**主动学习工具：加速系统综述的文献筛选**

开源机器学习工具，用于大规模文本数据集的交互式筛选。用户导入 CSV/RIS/XLSX 数据后，通过标注 Relevant/Not Relevant 训练 AI 模型持续改进记录排序，人工作为 oracle 判停。提供预配置 ELAS 模型与自定义组件、全标注数据集上的模拟评估工具箱、自动重复记录隐藏、可编辑标签与进度看板；所有决策自动保存，不收集用户数据。需 Python 3.11+，经 pip 安装，另有 Docker 安装途径。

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

- 主动学习排序：模型随用户标注持续改进
- 模拟工具箱可在全标注数据集上评估模型性能
- 预配置 ELAS 模型与自定义组件扩展
- 自动重复记录隐藏与可编辑标签管理

## 适用场景

- 系统综述与荟萃分析中的文献筛选
- 对大规模文本数据集做优先级排序筛查
- 用模拟模式评估主动学习模型的性能
- 需要数据不出本地的隐私敏感筛选场景

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **ASReview LAB** is an open-source machine learning tool for efficient,
> L14: - **Active Learning**: Interactively prioritize records using AI models that
> L64: 4. **Start Screening**: Label records as Relevant or Not Relevant; the AI model

## 星数曲线

```mermaid
xychart-beta
    title "asreview/asreview 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1075 --> 1111
    line [1078, 1079, 1080, 1082, 1083, 1084, 1086, 1087, 1089, 1092, 1094, 1102, 1103, 1104, 1105, 1107, 1108, 1108]
```

2026-11-27 1,078 → 2026-12-26 1,108（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `036dba1b6fc4` · [字段定义](../../DATASET.md)*
