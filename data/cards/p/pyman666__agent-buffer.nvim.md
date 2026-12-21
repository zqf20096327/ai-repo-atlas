# pyman666/agent-buffer.nvim

⭐ 25 · Lua · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI Agent 作为 Neovim 原生终端 buffer 运行的插件**

轻量 Neovim 插件（Lua，零外部依赖，MIT），核心理念是 Agent 只是在 Neovim buffer 中运行的终端进程：不做聊天 UI、不接管 buffer/窗口/标签，全部交给 Neovim 原生机制，只补充面向 Agent 的默认配置、生命周期命令（打开/新建/重启/终止）与扩展点。内置 pi/claude/opencode/codex/copilot 五个 profile，支持发送行/可视选区/当前文件、会话续接、智能 Esc 识别 Agent 内对话框、退出通知，Windows 一等支持（.cmd 变体规避 E903）。要求 Neovim 0.13+，通过 lazy.nvim 安装，版本号与 Neovim 世代对齐并维护旧系列分支。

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

- 任意 CLI Agent 即终端 buffer，零外部依赖（仅 Neovim 内置 API）
- 内置 5 个 Agent profile，支持自定义 profile 与会话续接
- send_line/send_visual/open_current_file 上下文发送
- 智能 Esc：识别 Agent 内对话框时转发 Esc，否则返回 Normal 模式

## 适用场景

- 在 Neovim 里以原生终端方式运行 Claude Code/codex 等 CLI Agent
- 把当前行或可视选区作为上下文发给 Agent
- 同时运行多个 Agent 并用两级键位分别寻址
- Windows/macOS/Linux 上统一管理 Agent buffer 生命周期

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L17: Not tied to any specific Agent, no chat UI, no Agent manager. Buffers, windows, and tabs are left to
> L75: **Popular Agent profiles are built in, out of the box** (no hand-writing): `pi`, `claude`, `opencode`, `codex`, `co

## 星数曲线

```mermaid
xychart-beta
    title "pyman666/agent-buffer.nvim 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 27
    line [4, 6, 11, 17, 18, 20, 21, 22, 23, 24, 25]
```

2026-12-05 4 → 2026-12-21 25（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b116e22890be` · [字段定义](../../DATASET.md)*
