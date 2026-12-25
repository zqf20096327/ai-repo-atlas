# pyman666/agent-buffer.nvim

⭐ 63 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI coding agent 作为 Neovim 原生终端 buffer 运行的插件**

一个零依赖的 Neovim 插件（Neovim 0.13+，MIT），将任意 CLI agent 作为普通终端 buffer 运行，buffer/window/tab 管理完全交给 Neovim 原生机制，插件只提供面向 agent 的默认配置、生命周期命令（启动/重启/终止）与扩展点。内置 pi/claude/opencode/codex/copilot 五个 profile，按 OS 适配命令解析（Windows 用 .cmd）；每个 agent 附带内置客户端，可跨 buffer 发送消息实现 agent 间通信；支持编辑器向 agent 发送行/选区、智能 <Esc> 处理对话框、文件变更后自动刷新。提供 YouTube 与 Bilibili 演示视频。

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

- 任意 CLI agent 以原生终端 buffer 运行，零外部依赖
- 内置 agent 间消息传递（无需 MCP、无额外进程）
- 五个内置 profile，按 OS 适配命令，支持会话恢复
- :checkhealth 自检 profile 可执行性

## 适用场景

- 在 Neovim 中并排运行多个 CLI coding agent
- 让一个 agent 把任务转交给另一个 agent（如 review agent 通知编码 agent）
- 用 Visual 选择把代码行直接发给 agent 处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L46: - **Any CLI Agent as a plain terminal buffer** — buffers, windows and tabs stay 100% Neovim (`:ls`, `:split`,
> L120: **Popular Agent profiles are built in, out of the box** (no hand-writing): `pi`, `claude`, `opencode`, `codex`, `c

## 星数曲线

```mermaid
xychart-beta
    title "pyman666/agent-buffer.nvim 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 68
    line [4, 6, 11, 17, 18, 20, 21, 22, 23, 24, 25, 26, 35, 63]
```

2026-12-05 4 → 2026-12-25 63（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `024e4ecd0b98` · [字段定义](../../DATASET.md)*
