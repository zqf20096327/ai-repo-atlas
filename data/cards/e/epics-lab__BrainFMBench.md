# epics-lab/BrainFMBench

⭐ 39 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护

**结构脑 MRI 基础模型的公开活体基准与排行榜**

一个持续更新的结构脑 MRI 基础模型评测基准：所有模型以冻结编码器形式在五个 Reproducible Brain Charts 队列的相同受试者上提取特征，再用线性探针与随机森林预测性别、年龄、BMI 及心理健康得分，与 FreeSurfer 基线对比。研究者通过 PR 提交 model.yaml、extract.py 与权重链接即可上榜；特征提取在维护方集群运行，评分在 GitHub Actions 中公开可复现。代码 MIT 许可，数据标签遵循各数据集自身条款，季度发布新版本。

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

- 44 个机构、12 个国家的模型在相同受试者与统一探针协议下评测
- PR 提交新模型，排行榜随合并自动更新
- 评分在 CI 中公开运行，依赖固定版本保证可复现
- 季度批量发布新数据集、任务与预处理选项

## 适用场景

- 对比自己的脑 MRI 基础模型与 FreeSurfer 基线的表现
- 为论文引用现成的模型评测表格与 LaTeX 输出
- 用 VoxelQC 检查评测输入的 MRI 图像质量

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L19: Every model runs as a frozen encoder on the same subjects from five Reproducible Brain Charts cohorts,
> L21: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.

## 星数曲线

```mermaid
xychart-beta
    title "epics-lab/BrainFMBench 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 40
    line [22, 23, 25, 31, 32, 33, 34, 35, 36, 37, 39, 39]
```

2026-12-10 22 → 2026-12-26 39（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f0d21d2408f4` · [字段定义](../../DATASET.md)*
