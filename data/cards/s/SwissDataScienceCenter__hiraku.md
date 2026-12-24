# SwissDataScienceCenter/hiraku

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/SwissDataScienceCenter/hiraku) · [官网](https://swissdatasciencecenter.github.io/hiraku/) · 组织维护

**人机协作的数据科学研究工作流工具包**

Hiraku 由瑞士数据科学中心维护，为人类与 agent 协作的数据科学研究提供共享工作区与结构：以 hiraku.yml 配置项目、用 Markdown+YAML（Open Knowledge Format）记录研究任务与实验、通过 PSI/J 执行器运行或提交本地/Renku/Slurm 作业、从 CSV/MLflow/Weights & Biases 读取运行结果做排行榜比较，并支持定义 LangGraph 工作流协调步骤。需 Python 3.11+ 与 uv，处于 Beta 阶段，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 Open Knowledge Format（Markdown+YAML）记录研究任务、实验与结果并关联运行与代码
- 作业可提交至本地、Renku、Slurm 执行器并传递记录/作业 ID 做结果归因
- 排行榜读取 CSV、MLflow 或 Weights & Biases 的运行结果进行跨实验比较
- 支持定义项目专属 LangGraph 工作流，带会话历史与检查点

## 适用场景

- 在现有数据科学项目中初始化共享结构，让人与 agent 协作开展实验
- 跨实验汇总比较模型运行指标，维护排行榜
- 将作业提交到 Slurm 等执行器并追踪结果归因

## 场景标签

`Agent 框架` `工作流自动化` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L15: Designed to support **user-driven development and scalable agentic workflows**, Hiraku provides a customizable work
> L55: - **Workflows** — define project-specific LangGraph

## 星数曲线

```mermaid
xychart-beta
    title "SwissDataScienceCenter/hiraku 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2ac19354eb14` · [字段定义](../../DATASET.md)*
