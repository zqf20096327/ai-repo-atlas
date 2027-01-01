# KristjanPikhof/Pi-Agents-Team

⭐ 19 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KristjanPikhof/Pi-Agents-Team) · [官网](https://npmjs.com/package/pi-agents-team) · 个人维护

**把单个 Pi 编码会话扩展为多 agent 后台协作团队的插件**

Pi 编码工具的扩展：将一个 Pi 会话作为 orchestrator，把任务委派给后台 RPC worker agents，自动回答 worker 的常规问题并将结果汇总给用户。提供 /team 面板查看 worker 活动并可接管控制，支持路径写入检查、Verified 独立 diff 审查、Git worktree 隔离，以及 /team-steer、/team-stop、/team-result 等命令管理运行中的 worker。无需配置文件即可启动，需要 macOS/Linux、Node.js ≥22.19.0 与 Pi ≥1.1.0；Windows 存在已知缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单会话编排多个后台 RPC worker agents
- /team 面板查看活动、接管控制（按键选择 agent 与可编辑文件）
- Verified 模式独立 diff 审查与 Git worktree 隔离
- 全套 /team-* 命令：steer、stop、result、reply、enable 切换

## 适用场景

- 把大任务拆给多个后台 agent 并行处理代码修改
- 在面板中审查每个 worker 的活动与最终结果
- 用 Git worktree 隔离各 agent 的写路径避免冲突

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Pi-Agents-Team** turns one Pi session into a multi-agent team. Your main session (the **orchestrator**) delegates 
> L7: You need macOS or Linux (Windows has known gaps), Node.js `>=22.19.0`, Git, and Pi `>=1.1.0` (tested with `1.11.0`).

## 星数曲线

```mermaid
xychart-beta
    title "KristjanPikhof/Pi-Agents-Team 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-01 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b56d9139ba3e` · [字段定义](../../DATASET.md)*
