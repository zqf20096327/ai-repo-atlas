# humanfia/humanize

⭐ 564 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**调度多个 coding agent 的运行基础设施：预算、环境与记录**

Humanize（hmz）定位为 flow 运行之上的基础设施：一个 flow（用 Python 或任意程序按 hmz.toml 清单编写）向多个 nous（harness+账户+模型+effort）发起请求，系统负责调度、重试与降级、统一预算控制，并保留可恢复、可追踪的运行记录。代理环境可分布在本机、SSH 主机、Docker 容器、Slurm 集群。提供 CLI、TUI、Web 界面与 Python SDK，附桌面安装包；自身不内置任何 flow，需从 flowverse 安装或自写。面向使用 Claude Code、Codex 等 coding agent CLI 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 调度多个 nous（harness/账户/模型/effort），带重试与降级链
- 统一预算控制（budget.cost）与可恢复、可追踪的运行记录
- 环境驱动支持本机、SSH、Docker、Slurm
- 提供 CLI/TUI/Web/Python SDK 与 macOS、Windows 桌面安装包

## 适用场景

- 用一条 flow 编排多个 coding agent 并控制总花费
- 把 agent 任务分布到 SSH 主机、容器或 Slurm 集群上运行
- 为自研 agent flow 找一个带记录与恢复能力的调度层
- 中断后从记录恢复并追踪长时间运行的 agent 任务

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a program that says what to ask and of
> L9: nous is a harness, an account, a model and an effort -- gives each agent an environment to work
> L19: done by one model in one session, so what Humanize is built around is the scheduling: many

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 441 --> 575
    line [452, 458, 463, 467, 471, 509, 514, 520, 523, 529, 531, 532, 533, 535, 537, 540, 543, 545, 547, 548, 550, 562, 564]
```

2026-12-02 452 → 2026-12-31 564（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a6dd646a2c3d` · [字段定义](../../DATASET.md)*
