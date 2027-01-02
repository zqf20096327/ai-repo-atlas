# nicknisi/fleet

⭐ 44 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nicknisi/fleet) · 个人维护

**tmux 中多 AI agent 会话的终端仪表盘**

一个编译为 Bun 二进制的终端 TUI 仪表盘，运行在 tmux 内：通过 Claude Code 插件钩子实时追踪 agent 状态，Codex 与 pi 通过各自配置接入，无集成的 agent（aider、opencode 等）则从进程表发现。按紧急度排序显示七种 agent 状态，支持发送提示词、审批权限请求、预览窗格、透传交互、按仓库 worktree 分组以及状态来源追溯覆盖层。依赖已安装的 tmux；发送与杀会话均有状态门控与确认机制。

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

- 通过 hooks / 配置注入 / 进程表三种方式追踪 agent 状态
- 七种状态按紧急度排序，头部实时汇总条统计整体情况
- 预览窗格与透传模式直接操作 agent 的 tmux 窗格
- 状态门控：拒绝向等待权限或提问中的会话发送/杀进程

## 适用场景

- 同时运行多个 Claude Code 会话时统一查看哪个需要人工介入
- 在不离开单个 tmux 窗格的情况下审批权限提示并发送新提示词
- 用侧边栏或弹窗随时监控 tmux 中所有活动 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal dashboard for managing multiple AI agent sessions in tmux.
> L5: Fleet watches your Claude Code sessions, shows which agents need attention, and lets you send prompts — all from a s
> L29: Fleet hooks into Claude Code's event system to track agent state in real time. Install the plugin after building:

## 星数曲线

```mermaid
xychart-beta
    title "nicknisi/fleet 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-04 43 → 2027-01-02 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `da0ff22e6486` · [字段定义](../../DATASET.md)*
