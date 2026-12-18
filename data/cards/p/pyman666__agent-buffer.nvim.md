# pyman666/agent-buffer.nvim

⭐ 23 · Lua · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**把编码 Agent 作为 Neovim 原生终端 buffer 运行的插件**

一个轻量 Neovim 插件（要求 Neovim 0.11+，零外部依赖），将 Agent 作为运行在 Neovim buffer 中的终端进程管理：提供按 profile 的生命周期命令（打开/新建/重启/终止）、发送行/选区到 Agent 的 Lua API 与 <Plug> 映射、buffer 元数据与 User 事件供 statusline 集成，以及基于 autoread+checktime 的文件变更刷新（不覆盖已修改 buffer）。内置 pi/claude/opencode/codex 四个 profile，可深度合并自定义；不提供聊天 UI，窗口管理交给 Neovim 原生机制。文档记录了 checktime 竞争窗口等已知局限与 E1-E6 实验脚本。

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

- 内置 pi/claude/opencode/codex profile，按 OS 适配命令变体
- 发送行/可视选区到 Agent 的 API 与 <Plug> 映射，支持多 Agent 两级键位绑定
- 暴露 vim.b.agent_buffer 元数据与 User 事件供状态栏集成
- Agent 编辑文件后 autoread+checktime 刷新未修改 buffer

## 适用场景

- 在 Neovim 内以原生 buffer/窗口方式运行编码 Agent
- 向 Agent 发送当前行或选区代码并管理其进程生命周期
- 同时运行多个 Agent 并用统一键位在 pi/claude/opencode/codex 间切换

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L8: Neovim's native mechanisms. The plugin only adds a handful of Agent-oriented defaults, lifecycle
> L25: **Popular Agent profiles are built in, out of the box** (no hand-writing): `pi`, `claude`, `opencode`, `codex`.

## 星数曲线

```mermaid
xychart-beta
    title "pyman666/agent-buffer.nvim 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 24
    line [4, 6, 11, 17, 18, 20, 21, 22, 23, 23]
```

2026-12-05 4 → 2026-12-18 23（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `864882c984f7` · [字段定义](../../DATASET.md)*
