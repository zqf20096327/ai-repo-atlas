# pyman666/agent-buffer.nvim

⭐ 94 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pyman666/agent-buffer.nvim) · 个人维护 · 中文 README

**把任意 CLI Agent 作为 Neovim 原生终端 buffer 运行的插件**

一个轻量 Neovim 插件，将 CLI Agent 视为运行在 Neovim buffer 内的终端进程：不绑定特定 Agent、无聊天 UI，buffer/窗口/tab 管理完全交给 Neovim 原生机制。内置 6 个 Agent profile（pi、claude、opencode、codex、copilot、agy），按操作系统解析命令；支持编辑器向 Agent 发送行/选区、Agent 生命周期管理（启动/重启/终止）、Agent 间通过 Neovim RPC 中枢互发消息/广播/spawn，以及基于 Neovim 0.13 filewatcher 的文件自动刷新。要求 Neovim 0.13+，零外部依赖，MIT 许可。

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

- 任意 CLI Agent 作为纯终端 buffer，buffer/窗口/tab 由 Neovim 原生管理
- 内置 6 个 Agent profile，按 OS 解析命令，支持自定义 profile 与会话恢复
- Agent 间消息传递：tell/read/key/wait/broadcast/spawn，无额外进程、无 MCP
- 零外部依赖，提供 <Plug> 映射与 :checkhealth 检查

## 适用场景

- 在 Neovim 中直接以终端方式运行和切换多个 CLI 编码 Agent
- 把编辑器中的行/选区/文件路径发送给 Agent 处理
- 让多个 Agent 通过消息机制协作并互相 spawn

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A lightweight Neovim plugin: **an Agent is just a terminal process running inside a Neovim buffer.**
> L33: - **Agents that talk to each other** — every Agent ships with a tiny client: `tell` a sibling, `read` its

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `52919b170587` · [字段定义](../../DATASET.md)*
