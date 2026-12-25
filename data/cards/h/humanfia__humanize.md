# humanfia/humanize

⭐ 545 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**面向 coding agent 的流程调度基础设施：管理预算与环境**

Humanize (hmz) 定位为 agent 流程的运行基础设施：调度多个 nous（harness+账号+模型+努力档位），为本机、SSH、容器或集群中的每个 agent 提供工作环境，统一预算约束，并保留可恢复、可追踪的运行记录。自身不附带任何 flow，flow 由官方 flowverse 安装或用 Python + hmz.toml 自行编写。提供 Desktop（macOS dmg / Windows 安装包）与 CLI（uv 安装，需 Python 3.13+）两种形态，支持 TUI/Web 界面、TCP/P2P 远程连接器及可选 agent 后端扩展。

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

- 调度多个 nous 并支持重试与故障回退
- 环境可分布于本机、SSH、Docker、Slurm 或集群
- 统一预算约束（如 budget.cost）与可恢复的运行记录
- 可选 TUI/Web 界面、TCP/P2P 连接器与 agent 后端扩展

## 适用场景

- 用一个 flow 长时间驱动多个编码 agent 完成大型任务
- 在多台机器/容器上分配 agent 运行环境并统一控制预算
- 通过 hmz skill add 让 coding agent 学会调用 hmz 命令行

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a Python program that says what to ask and of
> L8: whom; Humanize is what it runs on. It schedules the many different nous a flow asks for -- a
> L11: budget, and keeps the record it can be resumed and traced from.

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 429 --> 555
    line [439, 444, 445, 446, 449, 452, 458, 463, 467, 471, 509, 514, 520, 523, 529, 531, 532, 533, 535, 537, 540, 543, 545]
```

2026-11-26 439 → 2026-12-25 545（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `47ff5de826e5` · [字段定义](../../DATASET.md)*
