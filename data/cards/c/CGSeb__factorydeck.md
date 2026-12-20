# CGSeb/factorydeck

⭐ 3 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/CGSeb/factorydeck) · 个人维护

**AI 软件工厂的自托管仪表盘：按 issue 与角色展示成本与摩擦**

FactoryDeck 是 factorydeck-skills（安装在项目中的 AI 软件工厂）的配套仪表盘，以自托管实例形式供团队使用。它通过各机器上的 CLI、git 主机与 issue 跟踪器采集数据，展示自治率、质量、流程与 token 消耗等指标，追踪每个 issue 的 agent 线程、评审轮次与人工介入点，汇总工具错误等摩擦并生成可交给 agent 修复的报告；会话日志保留在本地机器。支持 Linear/Jira issue 跟踪器与 GitHub/GitLab 代码托管，提供管理者与开发者账号体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 展示自治率、质量、流程与 token 随时间的统计
- 按角色拆分功能与 bug 的会话、评审轮次、分数与 token
- 汇总工具错误与受阻停止，生成可交 agent 修复的摩擦报告
- 支持 Linear/Jira 与 GitHub/GitLab 接入，含账号与邀请机制

## 适用场景

- 观察 AI agent 软件工厂的运行状况并定位卡点
- 按 issue 追溯每个 agent 线程与评审记录
- 团队从站点排队构建或修复任务并跟踪 runner

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: FactoryDeck is the dashboard of **factorydeck-skills**, an AI software factory you install in your projects. It sho
> L18: It is one dashboard for the whole team, on an instance you host, fed by a CLI on each machine and by your git host 

## 星数曲线

```mermaid
xychart-beta
    title "CGSeb/factorydeck 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `98822ea8deb1` · [字段定义](../../DATASET.md)*
