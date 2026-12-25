# mims-harvard/Madrigal

⭐ 45 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mims-harvard/Madrigal) · [官网](https://zitniklab.hms.harvard.edu/projects/Madrigal) · 组织维护

**从临床前多模态数据预测药物组合结局的模型库**

哈佛团队发布的开源模型库：以分子结构、知识图谱、细胞活力与转录组等临床前数据为输入，预测药物组合的结局（如药物相互作用），输出预测分数与在 DrugBank 全药物对中的归一化排名。环境通过 mamba/conda 创建并 pip 以可编辑模式安装；数据与 checkpoint 需从 Harvard Dataverse 下载，论文级排名查询依赖约 170 GB 磁盘的预计算分数。训练分三个阶段，提供 SLURM 脚本，单 GPU 约 1 小时完成一次 DrugBank 微调。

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

- 多模态输入：分子图、知识图谱、细胞活力与转录组
- 五个 checkpoint 集成推理，预测分数含 DrugBank 全对排名
- 三阶段训练流程，提供 SLURM 脚本与微调命令示例
- 支持自定义数据集（binary/multiclass/multilabel 任务）

## 适用场景

- 查询特定药物对的结局预测分数及其相对排名
- 在 BeatAML、PDX 等自有队列上微调评估组合疗效
- 复现论文各图表的分析与基准对比

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Madrigal is an open-source model for predicting drug combination outcomes from multimodal preclinical data. This rep
> L25: Building the environment takes about an hour (see the mamba installation guide if you do not have mamba yet). It ta
> L98: Madrigal is trained in three stages. The scripts below are SLURM job scripts: edit the `#SBATCH` header and `base` 

## 星数曲线

```mermaid
xychart-beta
    title "mims-harvard/Madrigal 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-26 45 → 2026-12-25 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dd458477ecd5` · [字段定义](../../DATASET.md)*
