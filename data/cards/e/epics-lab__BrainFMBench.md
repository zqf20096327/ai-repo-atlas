# epics-lab/BrainFMBench

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护 · 中文 README

**冻结脑结构 MRI 基础模型的持续公开基准，PR 提交模型**

BrainFMBench 是一个持续更新的基准项目：将结构脑 MRI 基础模型作为冻结编码器，在五个 Reproducible Brain Charts 队列的同一批受试者上提取特征，用线性探针与随机森林预测性别、年龄、BMI、心理健康等分数，并与 FreeSurfer 基线并列排名。贡献者通过 pull request 提交 model.yaml 与 extract.py，特征提取在联盟计算集群执行，评分在 GitHub Actions CI 中公开可复现运行；排行榜每季度批量发布新数据集与任务。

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

- 冻结编码器特征 + 线性/随机森林双探针的统一评分协议
- 评分在 GitHub Actions CI 中公开可复现，依赖版本固定
- PR 提交即合并即上榜，季度批量发布新数据集与任务
- 18 个模型来自 12 个国家的 45 家机构，附交互式机构地图

## 适用场景

- 比较自己模型与已收录 18 个模型在同一协议下的表现
- 论文中引用其现成的 LaTeX 排名表
- 投稿前用 VoxelQC 本地检查 MRI 输入质量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L21: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.
> L89: BrainFMBench splits the work between a computing cluster and GitHub actions:

## 星数曲线

```mermaid
xychart-beta
    title "epics-lab/BrainFMBench 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 44
    line [22, 23, 25, 31, 32, 33, 34, 35, 36, 37, 39, 42, 42]
```

2026-12-10 22 → 2027-01-02 42（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ac1bc39bc503` · [字段定义](../../DATASET.md)*
