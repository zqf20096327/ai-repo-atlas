# lambdalisue/nvim-aibo

⭐ 86 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lambdalisue/nvim-aibo) · 个人维护

**Neovim 内的 AI CLI 助手集成插件，统一管理 claude/codex/ollama 等交互式工具**

纯 Lua 编写的 Neovim 插件（要求 0.10.0+），在编辑器内通过浮动窗口与终端控制台运行 AI 助手 CLI（Claude、Codex、Ollama、Rovo）及任意交互式命令行工具（python/node REPL、psql 等）。为支持的 AI 工具提供专用按键映射（模式切换、todo 显示、transcript 查看）、命令/参数/模型名补全，并通过 :AiboSend 将缓冲区内容直接发送到 CLI 会话。README 标注当前处于 beta 阶段，API 与功能可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 Claude/Codex/Ollama/Rovo CLI 支持，含工具专用按键映射与补全
- 支持任意交互式 CLI 工具（REPL、数据库客户端等）
- 浮动窗口界面与透明提示输入层，:AiboSend 发送缓冲区内容
- 纯 Lua 实现，支持工具级配置与键位定制

## 适用场景

- 在 Neovim 中不切窗口直接与 Claude Code 等 CLI 对话
- 把当前缓冲区代码片段或报错信息直接发给 AI 助手
- 在编辑器内管理 python/node REPL 或 psql 等交互式终端

## 场景标签

 · 领域:开发者工具/编辑器插件

## 证据(README 行号)

> L9: AI Bot Integration and Orchestration for Neovim
> L20: Aibo (from Japanese "companion") is designed as your AI companion in Neovim, providing seamless integration with AI
> L23: - **Optimized for AI assistants** with built-in support:

## 星数曲线

```mermaid
xychart-beta
    title "lambdalisue/nvim-aibo 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-11-29 86 → 2026-12-28 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9c05b50208a4` · [字段定义](../../DATASET.md)*
