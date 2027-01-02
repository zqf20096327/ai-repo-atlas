# dusk1644/agent-buffer.nvim

⭐ 160 · Lua · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dusk1644/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI agent 作为 Neovim 终端 buffer 运行的插件**

一个零依赖的 Neovim 插件：将 CLI agent 作为原生终端 buffer 运行，buffer/窗口/标签管理完全交给 Neovim 原生机制，不提供聊天 UI 或 agent 管理器。内置六个 agent profile（含 per-OS 命令解析与会话恢复），支持编辑器向 agent 发送行/选区/文件路径，并通过 Neovim 作为枢纽实现 agent 间消息传递（tell/read/broadcast/spawn），无需额外进程或 MCP。要求 Neovim 0.13+，MIT 许可，提供 Windows/macOS/Linux 支持。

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

- 任意 CLI agent 以纯终端 buffer 形式运行，零外部依赖
- agent 间互发消息/广播/读取输出/spawn，经 Neovim 枢纽无 MCP
- 六个内置 profile（pi/claude/opencode/codex/copilot/agy），支持自定义 profile 与会话恢复
- Smart <Esc> 对话框识别与文件变更自动刷新（依赖 0.13 filewatcher autoread）

## 适用场景

- 在 Neovim 中直接与 claude/codex 等 CLI agent 交互而无需聊天 UI
- 让多个 agent 通过 buffer 互相发消息协同工作
- 向 agent 发送当前行、选区或文件路径作为上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L17: Not tied to any specific Agent, no chat UI, no Agent manager. Buffers, windows, and tabs are left to
> L22: > If you enjoy crafting your own Neovim config, `agent-buffer.nvim` is all you need — a pure, zero-dependency Agent

## 星数曲线

```mermaid
xychart-beta
    title "dusk1644/agent-buffer.nvim 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 88 --> 166
    line [94, 143, 160, 160]
```

2026-12-28 94 → 2027-01-02 160（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `161668231b7a` · [字段定义](../../DATASET.md)*
