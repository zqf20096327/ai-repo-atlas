# epics-lab/BrainFMBench

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护

**脑结构 MRI 基础模型基准：冻结特征在多任务下统一评测**

针对结构脑 MRI 基础模型的持续更新基准：所有模型以冻结编码器形式在 Reproducible Brain Charts 五个队列的相同被试上提取特征，再用线性探针与随机森林预测性别、年龄、BMI 及心理健康评分，并与 FreeSurfer 基线对比。贡献者通过 PR 提交 model.yaml 与 extract.py，特征提取在 Alliance 集群运行，打分在 GitHub Actions 中公开可复现地执行，排行榜自动更新。代码 MIT 许可，数据标签遵循各数据集条款（CC BY-NC-SA 4.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个模型在五数据集、多任务下统一冻结特征评测，含 FreeSurfer 基线
- PR 提交制：模型合并后即时上榜，季度发布新数据集与任务
- 特征提取在集群执行，打分在 CI 中公开可复现（依赖已锁定）
- 提供 VoxelQC 本地浏览器工具审查 MRI 输入质量

## 适用场景

- 提交自己的脑 MRI 基础模型进入公开排行榜对比
- 为论文选取与引用统一的模型评测表格（LaTeX 表）
- 核查基准分数的生成过程并复现打分结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L19: Every model runs as a frozen encoder on the same subjects from five Reproducible Brain Charts cohorts,
> L21: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.

## 星数曲线

```mermaid
xychart-beta
    title "epics-lab/BrainFMBench 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 44
    line [22, 23, 25, 31, 32, 33, 34, 35, 36, 37, 39, 42, 42]
```

2026-12-10 22 → 2027-01-01 42（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `25e81646c50e` · [字段定义](../../DATASET.md)*
