# dusk1644/agent-buffer.nvim

⭐ 160 · Lua · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dusk1644/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI Agent 作为 Neovim 原生终端 buffer 运行的插件**

轻量 Neovim 插件（Lua，零外部依赖，MIT），将 CLI Agent 作为普通终端进程运行在 Neovim buffer 中，buffer/窗口/标签页管理交由 Neovim 原生机制。内置 6 个 Agent profile（pi/claude/opencode/codex/copilot/agy），支持按 OS 解析命令、自定义 profile、会话续接；Agent 之间可通过 Neovim 中枢互发消息、广播、读取输出、按键与互相 spawn，无需额外进程或 MCP。要求 Neovim 0.13+，通过 lazy.nvim 安装。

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

- 任意 CLI Agent 作为纯终端 buffer，buffer/窗口/标签由 Neovim 原生机制管理
- Agent 间消息/广播/读取输出/按键/spawn，无额外进程、无 MCP
- 6 个内置 profile，按 OS 解析命令（Windows .cmd/.exe），支持自定义 profile 与会话续接
- 依赖 Neovim 0.13 的 filewatcher autoread 自动刷新 Agent 修改的文件

## 适用场景

- 在 Neovim 中以原生终端方式运行和管理多个 CLI coding agent
- 让多个 Agent 互相发消息协作（如一个 Agent 读取另一个的输出）
- 从编辑器把当前行或可视选区发送给 Agent 处理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4b90825ccb20` · [字段定义](../../DATASET.md)*
