# sturlabragason/fleet

⭐ 12 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sturlabragason/fleet) · [官网](https://sturlabragason.github.io/fleet/) · 个人维护

**在单个 tmux 窗口并行运行并监督多个 AI 编码 agent 的 Go 工具**

fleet 将 Copilot CLI、Claude Code、agy、vibe、Pi 等编码 agent 会话放进一个 tmux 窗口：每个 agent 一个每秒刷新的状态瓦片，按“等待用户”优先排序；提供 1/2/4/6/9 布局的实时交互窗格墙；admiral agent 通过 fleet_* MCP 工具读取其他 agent 状态、查看屏幕、发送提示并生成/关闭会话。git 仓库中每个 agent 独占 worktree 与分支，提供 spend 统计、park/wake、会话收养等功能。需 tmux 3.3+ 与对应 agent CLI，Windows 经 ACP 运行但无总览与窗格墙。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每秒刷新的状态瓦片，经 ACP 或屏幕读取识别 working/waiting/error/stuck/idle
- admiral agent 用 fleet_* MCP 工具监督其余 agent，可接入 Claude Desktop
- git 仓库中每个 agent 独立 worktree/branch，附 touching 检查与 merge 流程
- 26 套主题、fake agent 模式可在不消耗 token 的情况下试用

## 适用场景

- 同时跑多个编码 agent 时集中查看谁在等待我
- 让 admiral agent 代为汇报进度、转发提示、增减 agent
- 在 git 仓库并行派发多个改动并在完成后合并

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: fleet runs your Copilot CLI, Claude Code, agy, vibe and Pi sessions side by side, shows each one as a status tile, 
> L29: fleet is for running many coding-agent sessions at once without visiting each one to see how it is doing. Everythin
> L35: - **The admiral.** An agent with `fleet_*` MCP tools to read status, peek at screens, send prompts, answer, spawn a

## 星数曲线

```mermaid
xychart-beta
    title "sturlabragason/fleet 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-27", "2026-12-31"]
    y-axis "stars" 7 --> 13
    line [8, 9, 12, 12]
```

2026-11-26 8 → 2026-12-31 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `25c4b1de0aea` · [字段定义](../../DATASET.md)*
