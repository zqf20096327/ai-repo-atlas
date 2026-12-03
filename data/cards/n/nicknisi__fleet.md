# nicknisi/fleet

⭐ 43 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/nicknisi/fleet) · 个人维护

**在 tmux 中管理多个 AI agent 会话的终端仪表盘**

基于 tmux 的终端 TUI 仪表盘：监控 Claude Code、Codex、pi 等编码 agent 会话，通过 hook 接入事件系统实时追踪 agent 状态，按紧急度排序显示哪些 agent 需要处理，支持发送 prompt、预览面板、权限确认、无集成的 agent（如 aider、opencode）经进程表发现。以编译的 Bun 二进制分发，Homebrew 安装，附带 Claude Code 插件与可选 tmux 侧边栏/弹窗。面向同时运行多个编码 agent 的 tmux 用户。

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

- 单一面板监控多个 AI agent 会话，按七种状态排序显示紧急度
- 经 hook 接入 Claude Code/Codex/pi 事件系统，实时追踪状态
- 支持发送 prompt、权限批准、状态门控防误操作
- 无集成的 agent 可经进程表自动发现

## 适用场景

- 同时运行多个 Claude Code 会话时集中监控与切换
- 快速发现哪个 agent 需要批准权限或回答问题
- 用侧边栏或弹窗在不离开当前窗格的情况下查看 agent 状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal dashboard for managing multiple AI agent sessions in tmux.
> L5: Fleet watches your Claude Code sessions, shows which agents need attention, and lets you send prompts — all from a s

## 星数曲线

```mermaid
xychart-beta
    title "nicknisi/fleet 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-12-03"]
    y-axis "stars" 37 --> 44
    line [38, 39, 38, 41, 42, 43, 43]
```

2026-10-31 38 → 2026-12-03 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1c45cd9a656c` · [字段定义](../../DATASET.md)*
