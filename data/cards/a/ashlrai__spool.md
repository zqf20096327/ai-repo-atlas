# ashlrai/spool

⭐ 118 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ashlrai/spool) · [官网](https://spoolsf.com) · 个人维护

**把已有编码 agent、模型与算力编排进一条验证循环的开发者工具**

Spool 是一个开源的"软件工厂"编排工具，将用户已接入的编码 agent（Claude Code、Codex、Devin、Grok Build、Antigravity 等）、API 模型与本地/远程计算资源统一调度：按配额余量与路由学习分配任务，以测试通过作为变更采纳依据，未决事项汇总给用户。提供桌面应用与 CLI（Rust 构建），支持 macOS/Linux/Windows 及 SSH 远程机器，结果以补丁或分支形式等待用户放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Balancer 按订阅配额余量与重置时间调度任务，自有模型兜底
- Router 从结果学习哪类任务适合哪个模型/档位
- Proof 机制：变更须有能复现失败的测试才被采纳
- Leader/Inbox 把需要人工决策的事项汇总为一处，可经 Telegram/Slack/Discord/邮件通知

## 适用场景

- 把多个订阅的闲置配额自动投入自己的开源或业务项目
- 夜间无人值守运行 agent 循环，醒来审查已验证的补丁
- 在多台本地与 SSH 机器间分配 agent 任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: into one. It hands out the work to the agents, models and computers you already have,
> L77: |Router|Learns from results which model, at which effort, does which kind of job well|1 job in 20 tries something n
> L198: |Agents|Claude Code, Codex, Grok Build, Devin and Antigravity. By their name also Muse Code, Grok Build's former C

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/spool 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 129
    line [8, 22, 89, 118]
```

2026-12-28 8 → 2027-01-01 118（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e7de54d74d49` · [字段定义](../../DATASET.md)*
