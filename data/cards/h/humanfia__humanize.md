# humanfia/humanize

⭐ 562 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**给 coding agent 流程做调度与预算管理的运行时基础设施**

自称 infrastructure 而非 flow：不规定向谁问什么，而是为 flow 调度多个 nous（harness+账号+模型+effort 组合），为本机、SSH、容器或集群中的每个 agent 提供工作环境，统一预算约束，并保留可恢复与可追溯的运行记录。默认安装含 CLI、Python SDK、守护进程与运行 agent 的 coganchor，提供 TUI/Web 界面与 DeepSeek、Kimi、litellm 等 agent 后端的可选扩展；本身不带 flow，需从 flowverse 安装或自写。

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

- 调度多个 nous（harness+账号+模型+effort），支持重试与 fallback
- 环境可分布在本机、SSH、Docker、Slurm 等驱动上
- 统一预算约束（如 budget.cost）与可恢复的运行记录
- 提供 TUI/Web 界面、守护进程服务与 hmz-connector 多机连接

## 适用场景

- 让多个 coding agent 在多台机器上协作跑同一个任务
- 给 agent 流程设置统一费用预算并追踪运行
- 用 ralph_loop 等现成 flow 自动完成测试修复

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a program that says what to ask and of
> L8: whom; Humanize is what it runs on. It schedules the many different nous a flow asks for -- a
> L37: Humanize CLI needs Python 3.13 or newer, uv, and a coding agent

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 438 --> 573
    line [449, 452, 458, 463, 467, 471, 509, 514, 520, 523, 529, 531, 532, 533, 535, 537, 540, 543, 545, 547, 548, 550, 562]
```

2026-12-01 449 → 2026-12-30 562（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `55147dd227a4` · [字段定义](../../DATASET.md)*
