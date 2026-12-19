# epics-lab/BrainFMBench

⭐ 35 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护

**结构脑 MRI 基础模型的持续评测基准与公开排行榜**

面向结构脑 MRI 基础模型的开源基准：所有模型以冻结编码器形式在五个 Reproducible Brain Charts 数据集的同一批被试上提取特征，再用线性探针与随机森林预测性别、年龄、BMI 及心理健康评分等任务。特征抽取在 Alliance 集群上运行，评分通过 GitHub Actions 公开复现；贡献者以 PR 提交 model.yaml 与 extract.py，排行榜自动更新。每季度发布新版本，模型经维护者审核后才在集群上执行。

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

- 17 个模型在同一被试与同一探针协议下评分，排行榜公开可复现
- 评分在 GitHub Actions CI 中运行，任何人可验证结果来源
- 贡献模型走 PR 流程，合成数据预校验后才进入集群执行
- 依赖版本固定以保证运行间可复现

## 适用场景

- 为基础脑 MRI 模型查找公开排行榜上的可比结果
- 提交自己的模型进入统一协议的评测流程
- 在论文中引用现成的模型对比 LaTeX 表格

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L16: Every model runs as a frozen encoder on the same subjects from five Reproducible Brain Charts cohorts,
> L126: Dependencies are pinned (scikit-learn 1.7.1, numpy 2.4.2, pandas 2.2.3) so the

## 星数曲线

```mermaid
xychart-beta
    title "epics-lab/BrainFMBench 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 21 --> 36
    line [22, 23, 25, 31, 32, 33, 34, 35]
```

2026-12-10 22 → 2026-12-19 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2d1750f27b9c` · [字段定义](../../DATASET.md)*
