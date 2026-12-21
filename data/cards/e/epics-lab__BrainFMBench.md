# epics-lab/BrainFMBench

⭐ 36 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/epics-lab/BrainFMBench) · [官网](http://www.epics-lab.ca/BrainFMBench/) · 组织维护

**冻结脑结构 MRI 基础模型的开放持续评测基准**

以 PR 提交制运行的活基准：贡献者提交 model.yaml 与特征提取脚本，模型作为冻结编码器在五个 Reproducible Brain Charts 队列的同一批受试者上运行，用线性探针与随机森林从特征预测性别、年龄、BMI 及心理健康分数，排行榜由 GitHub Actions 公开可复现地打分并自动更新。特征提取在 Alliance 集群上执行，仅回收特征向量；每季度发布新数据集与任务，新模型随 PR 合并即时上榜。代码 MIT 许可，标签为 CC BY-NC-SA 4.0。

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

- 18 个模型在同一受试者集合与统一探针协议下评测
- PR 提交制，排行榜随合并自动更新
- 打分在 CI 中公开运行，依赖版本固定以保证可复现
- 提供论文就绪的 LaTeX 表格与交互式排行榜站点

## 适用场景

- 比较不同脑 MRI 基础模型的表征质量
- 将自己的模型提交到公开排行榜获取跨任务评测
- 为论文引用现成的模型对比表格

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  A living benchmark for structural brain MRI foundation models
> L19: To add a model, open a pull request: see CONTRIBUTING.md. The leaderboard updates automatically.
> L37: **Models:** 3D-Neuro-SimCLR · AnatCL (Global) · AnatCL (Local) · BrainAxL-B · BrainIAC · Dinov3D-neuro · FOMO26 AMA

## 星数曲线

```mermaid
xychart-beta
    title "epics-lab/BrainFMBench 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 21 --> 37
    line [22, 23, 25, 31, 32, 33, 34, 35, 36, 36]
```

2026-12-10 22 → 2026-12-21 36（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0532033c430a` · [字段定义](../../DATASET.md)*
