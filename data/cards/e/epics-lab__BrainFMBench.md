# epics-lab/BrainFMBench

⭐ 39 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护 · 中文 README

**冻结结构脑 MRI 基础模型的开放持续评测基准**

以活基准形式运行的脑 MRI 基础模型评测项目：所有模型作为冻结编码器在五个 Reproducible Brain Charts 队列的同一批受试者上提取特征，再用线性和随机森林探针预测性别、年龄、BMI 与心理健康分数，并以排行榜呈现结果。模型通过 Pull Request 提交（model.yaml + extract.py + 权重链接），PR 校验在合成体数据上先运行；特征提取在 Alliance 计算集群执行，打分在 GitHub Actions CI 中公开可复现。代码 MIT 许可，标签为 CC BY-NC-SA 4.0，每季度发布一次新版本。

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

- 44 个机构、12 个国家的模型在同一数据与探针协议下统一评测
- 提交即评测：PR 合并后模型立即进入自动更新的排行榜
- 特征提取在集群执行，打分在 CI 中公开可复现
- VoxelQC 本地浏览器工具用于特征提取前审查 MRI 输入

## 适用场景

- 将新发布的脑 MRI 基础模型提交到统一基准对比表现
- 在论文中直接引用排行榜提供的 LaTeX 结果表
- 用统一的冻结特征协议复现下游探测实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L17: Every model runs as a frozen encoder on the same subjects from five Reproducible Brain Charts cohorts,
> L19: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `91cf683382da` · [字段定义](../../DATASET.md)*
