# pyman666/agent-buffer.nvim

⭐ 94 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**Neovim 插件：把任意 CLI agent 作为原生终端 buffer 运行**

一个零依赖的 Neovim 插件，将任意 CLI agent 作为普通终端进程运行在 Neovim buffer 中，buffer/窗口/tab 管理全部交由 Neovim 原生机制，无聊天 UI、无 agent 管理器、无 MCP、无额外进程。内置 6 个 profile（pi/claude/opencode/codex/copilot/agy），支持按 OS 解析命令、自定义 profile、会话续接、编辑器向 agent 发送行/选区/文件路径，以及 agent 之间通过 Neovim 互发消息、广播、读取输出、发送按键与互相 spawn。要求 Neovim 0.13+（旧系列分支维护 0.11/0.12）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 CLI agent 作为终端 buffer，支持 :ls/:split/:tab 等 Neovim 原生操作
- 内置 6 个 profile，按 OS（Windows .cmd/.exe）解析命令，可自定义并会话续接
- agent 间通信：tell/read/key/wait/broadcast/spawn，经 Neovim 中转、无 MCP
- 基于 Neovim 0.13 filewatcher autoread 的文件变更自动刷新

## 适用场景

- 在 Neovim 里直接以终端方式运行和切换多个 CLI coding agent
- 让多个 agent 通过消息机制协作完成一项编码任务
- 以最小侵入方式向 agent 发送当前行、选区或文件路径

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L17: Not tied to any specific Agent, no chat UI, no Agent manager. Buffers, windows, and tabs are left to
> L37: - **Agents that talk to each other** — every Agent ships with a tiny client: `tell` a sibling, `read` its

## 星数曲线

```mermaid
xychart-beta
    title "pyman666/agent-buffer.nvim 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 103
    line [4, 6, 11, 17, 18, 20, 21, 22, 23, 24, 25, 26, 35, 63, 88, 94]
```

2026-12-05 4 → 2026-12-27 94（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `70d3cdd3aa22` · [字段定义](../../DATASET.md)*
