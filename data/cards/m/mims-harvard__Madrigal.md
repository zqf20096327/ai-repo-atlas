# mims-harvard/Madrigal

⭐ 45 · Jupyter Notebook · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mims-harvard/Madrigal) · [官网](https://zitniklab.hms.harvard.edu/projects/Madrigal) · 组织维护

**临床前多模态药物组合效果预测模型，服务药理学研究**

Madrigal 是一个开源多模态模型，从分子结构、知识图谱、细胞活性与转录组学等临床前数据预测药物组合效果。代码支持推理（五个 checkpoint 集成评分与排名归一化）、三阶段训练流程，以及论文复现的系列 notebook。安装需通过 mamba 创建 conda 环境（约一小时），数据与 checkpoint 从 Harvard Dataverse 下载，完整 DrugBank 预计算评分约需 170 GB 磁盘。目标用户为药理学与精准医学方向的研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态输入：分子结构、知识图谱、细胞活性、转录组学
- 三个训练阶段：模态预训练、对比对齐、药物组合效果微调
- 提供论文全部图表的复现 notebook 与预计算评分下载脚本
- 支持用户以自有数据集替换训练与评估流程

## 适用场景

- 预测候选药物组合的疗效与不良事件风险
- 复现论文中的基准对比与消融实验
- 用自有临床前数据微调模型做新任务

## 场景标签

`多模态` `微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: Madrigal: A Unified Multimodal Model for Predicting Drug Combination Effects
> L5: Madrigal is an open-source model for predicting drug combination outcomes from multimodal preclinical data. This rep
> L92: - Prediction scores: precomputed scores for all DrugBank outcomes and drug pairs (shape 158 x 11,607 x 11,607, abou

## 星数曲线

```mermaid
xychart-beta
    title "mims-harvard/Madrigal 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-30 45 → 2026-12-29 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5e189b15cfd0` · [字段定义](../../DATASET.md)*
