# mims-harvard/Madrigal

⭐ 45 · Jupyter Notebook · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mims-harvard/Madrigal) · [官网](https://zitniklab.hms.harvard.edu/projects/Madrigal) · 组织维护

**从临床前多模态数据预测药物组合临床结果的科研模型**

Madrigal 是一个开源模型，从多模态临床前数据（分子结构、知识图谱、细胞活力、转录组学）预测药物组合结果。仓库提供模型代码、预训练检查点（Harvard Dataverse 分发）及推理、训练与论文分析用的 notebook。环境以 conda/mamba 安装，指定 PyTorch 与 CUDA 版本组合，可按本机 CUDA 版本调整；预测 DrugBank 全对排名分数需约 170 GB 磁盘空间的预计算数据。训练分三阶段，单 GPU 上一次 DrugBank 微调约一小时。面向药物组合药理学研究者。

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

- 多模态输入：分子图、知识图谱、细胞活力与转录组学数据
- 提供已发布检查点的推理 notebook 与三阶段训练脚本（SLURM）
- 预测分数在全部 DrugBank 药物对中做归一化排名（158×11607×11607 预计算数组）
- 包含论文全部图表的复现 notebook 与八个已有方法的基准对比

## 适用场景

- 查询特定药物组合在各结局上的预测分数
- 在自有药物组合数据集上微调并评估模型
- 复现论文中药物组合安全性与有效性的分析图表

## 场景标签

`科研工具` `多模态` `微调` · 领域:学习与行业

## 证据(README 行号)

> L1: Madrigal: Multimodal AI predicts clinical outcomes of drug combinations from preclinical data
> L5: Madrigal is an open-source model for predicting drug combination outcomes from multimodal preclinical data. This rep
> L25: Building the environment takes about an hour (see the mamba installation guide if you do not have mamba yet). It ta

## 星数曲线

```mermaid
xychart-beta
    title "mims-harvard/Madrigal 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-04 45 → 2027-01-02 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e26aba142afe` · [字段定义](../../DATASET.md)*
