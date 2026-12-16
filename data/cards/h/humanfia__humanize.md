# humanfia/humanize

⭐ 529 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 组织维护

**给 coding agent 排程与分配环境的运行时基础设施**

定位为 agent 流程的运行基础设施：本身不提供 flow，而是调度 flow 请求的多个 nous（harness、账号、模型、effort 的组合），为每个 agent 在本机、SSH、容器或集群分配工作环境，统一预算控制，并保留可恢复、可追溯的运行记录。以 CLI（uv 安装的 hmz）与 Desktop 桌面应用两种形式提供，flow 以 Python 程序形式从 flowverse 安装或自行编写。需已登录的 coding agent CLI 配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 nous 调度：重试与 fallback 逐个切换
- 环境可分布于本机、SSH、Docker、Slurm 集群
- 整次运行统一预算（budget.cost）与可恢复记录
- 不自带 flow，从 flowverse 安装或自写 Python flow

## 适用场景

- 在单一预算下驱动多个 coding agent 并行完成任务
- 把 agent 的执行环境放到远程主机或 Slurm 集群
- 用 Python 编写可复现的多 agent 工作流并追溯运行记录

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a Python program that says what to ask and of
> L8: whom; Humanize is what it runs on. It schedules the many different nous a flow asks for -- a
> L17: done by one model in one session, so what Humanize is built around is the scheduling: many
> L18: different nous, with retries and fallback from one to the next, on as many machines as the work

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 396 --> 541
    line [408, 411, 413, 414, 418, 423, 428, 436, 439, 444, 445, 446, 449, 452, 458, 463, 467, 471, 509, 514, 520, 523, 529]
```

2026-11-17 408 → 2026-12-16 529（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d5cf7377589e` · [字段定义](../../DATASET.md)*
