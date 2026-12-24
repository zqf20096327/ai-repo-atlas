# pyman666/agent-buffer.nvim

⭐ 35 · Lua · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI Agent 作为 Neovim 原生终端 buffer 运行的插件**

轻量 Neovim 插件，核心机制是把 Agent 视为普通终端进程：不提供聊天 UI、diff 审查或 Agent 管理，buffer/window/tab 完全交给 Neovim 原生机制处理。内置 pi/claude/opencode/codex/copilot 五个 profile，按 OS 适配命令（Windows 用 .cmd 规避 E903），提供生命周期命令、行/可视选区发送、智能 <Esc> 对话框识别、profile 深合并扩展与 Lua API。要求 Neovim 0.13+，零外部依赖，MIT 许可，支持 Windows/macOS/Linux。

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

- 任意 CLI Agent 均可作为终端 buffer 运行，5 个内置 profile
- 零外部依赖，仅用 Neovim 内置 API
- 智能 <Esc>：识别 Agent 内置对话框并按需转发按键
- 按 Neovim 大版本维护分支（0.13.x 活跃 / 0.12.x 仅修 bug）

## 适用场景

- 在 Neovim 里以原生终端方式运行 Claude Code/Codex 等 CLI Agent
- 把编辑器中的行或可视选区直接发送给 Agent 处理
- 同时运行多个 Agent 并用键位组合分别寻址
- 在 Windows 上原生使用 CLI Agent（.cmd 适配）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L17: Not tied to any specific Agent, no chat UI, no Agent manager. Buffers, windows, and tabs are left to
> L79: **Popular Agent profiles are built in, out of the box** (no hand-writing): `pi`, `claude`, `opencode`, `codex`, `co

## 星数曲线

```mermaid
xychart-beta
    title "pyman666/agent-buffer.nvim 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1 --> 38
    line [4, 6, 11, 17, 18, 20, 21, 22, 23, 24, 25, 26, 35]
```

2026-12-05 4 → 2026-12-24 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `31ec86ef4cd3` · [字段定义](../../DATASET.md)*
