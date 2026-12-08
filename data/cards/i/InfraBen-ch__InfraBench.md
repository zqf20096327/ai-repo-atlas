# InfraBen-ch/InfraBench

⭐ 34 · Shell · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/InfraBen-ch/InfraBench) · [官网](https://infraben.ch/) · 组织维护

**面向基础设施运维 Agent 的评测基准任务集**

InfraBench 在跨全栈（L1 硬件到 L4 应用）与运维生命周期（持久性、不变量、清理、风险）的真实基础设施事件上评测 AI Agent，评分不止于二元 pass/fail。仓库公开内容为策划的任务包（instruction、environment、verifier），共 12 个 HotInfra '26 任务及 hello-world 示例；评测运行时 Syscraft 尚未在此仓库发布，任务目前作为布局与验证器参考使用。附带论文、贡献指南与项目站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个 HotInfra '26 策划任务包（task.toml/instruction/environment/tests）
- 评分覆盖层级、生命周期与风险维度，非二元 pass/fail
- 环境以 Dockerfile 或 setup.sh+bootstrap.sh 形式定义
- 配套 arXiv 论文与项目站点/排行榜

## 适用场景

- 为基础设施运维 Agent 寻找可复用的评测任务与验证器
- 参照任务包格式编写自己的 benchmark 任务
- 查阅论文了解跨层、跨生命周期评测方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: **InfraBench** evaluates AI agents on realistic infrastructure incidents across the full stack (L1 hardware → L4 ap
> L35: This is the **public** InfraBench surface: curated task packages (instruction, environment, verifier). The evaluati

## 星数曲线

```mermaid
xychart-beta
    title "InfraBen-ch/InfraBench 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-12-08"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-08 31 → 2026-12-08 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `119eed9d7649` · [字段定义](../../DATASET.md)*
