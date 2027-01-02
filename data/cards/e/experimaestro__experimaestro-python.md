# experimaestro/experimaestro-python

⭐ 36 · Python · LGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/experimaestro/experimaestro-python) · [官网](https://experimaestro-python.readthedocs.io/) · 组织维护

**ML 实验管理器：类型化配置、依赖调度与缓存去重**

面向机器学习及其他计算研究的 Python 实验管理器。用户以类型化 Python 对象描述实验配置与任务，工具按依赖顺序执行，支持本地或 Slurm 集群两种 Launcher，并基于参数哈希去重避免重复计算。提供终端 TUI 与 Web UI 实时监控、结果目录自动组织，以及任务级能耗与 CO₂ 统计。通过 pip 安装，另附带供 LLM 编码助手使用的 agent skill。与作业调度器的差异在于聚焦实验逻辑而非调度本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于参数唯一 ID 的任务去重与结果缓存目录组织
- Direct/Slurm 双 Launcher，SSH 远程工作区跟踪集群实验
- 终端与 Web 双界面实时监控任务状态、进度与日志
- 任务能耗与 CO₂ 汇总统计

## 适用场景

- 多步骤实验（准备/训练/评估）的模型与超参对比
- 将同一套实验代码从本地迁移到 Slurm 集群运行
- 避免重复计算已完成的实验变体

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L6: **Experimaestro** is a Python experiment manager for machine learning and other computational research. You describe
> L8: Use it to compare models, hyperparameters, ablations or datasets when an experiment has several steps (prepare, trai

## 星数曲线

```mermaid
xychart-beta
    title "experimaestro/experimaestro-python 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-14 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c4d1d07a693c` · [字段定义](../../DATASET.md)*
