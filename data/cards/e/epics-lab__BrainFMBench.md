# epics-lab/BrainFMBench

⭐ 35 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护

**脑结构 MRI 基础模型的开放持续基准，供研究者提交评测**

一个面向结构性脑 MRI 基础模型的开放基准与排行榜：所有模型作为冻结编码器在五个 Reproducible Brain Charts 队列的同一批被试上运行，用统一的线性探针与随机森林从其特征预测性别、年龄、BMI 及心理健康分数。贡献者通过 pull request 提交 model.yaml 与 extract.py 即可上榜，特征提取在 Alliance 计算集群执行，打分在 GitHub Actions CI 中公开可复现地运行。排行榜按季度发布，新模型 PR 合并后立即更新；代码 MIT 许可，标签 CC BY-NC-SA 4.0（非商业）。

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

- 冻结特征 + 线性/随机森林双探针的统一评测协议
- PR 提交制：合并即上榜，CI 公开复现打分
- 覆盖 5 个 RBC 数据集、性别/年龄/BMI/心理分数等多任务
- 每季度发布新数据集与任务，历史版本可回溯

## 适用场景

- 提交自己的脑 MRI 基础模型与同行模型横向比较
- 为论文选取具有公开评测结果的脑 MRI 表征模型
- 复现排行榜分数或核查评测协议细节

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L16: Every model runs as a frozen encoder on the same subjects from five Reproducible Brain Charts cohorts,
> L18: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b984bf69b2fe` · [字段定义](../../DATASET.md)*
