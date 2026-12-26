# olimorris/codecompanion.nvim

⭐ 6,999 · Lua · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/olimorris/codecompanion.nvim) · [官网](https://codecompanion.olimorris.dev) · 个人维护

**Neovim 中的 LLM 编码助手插件，可接入多家模型与 CLI Agent**

一个 Neovim 插件，将编辑器与多家 LLM 及 CLI Agent 连接，内置 Agent Client Protocol（ACP）与 Model Context Protocol（MCP）支持。功能包括聊天缓冲区、行内代码变换与重构、代码审查（批准/拒绝 Agent 代码）、Editor Context、Slash Commands、Agent/Tools 与工作流、提示词库、多会话聊天，以及图片和 PDF 输入。开箱支持十余家模型提供商，也允许用户自带适配器；支持 CLAUDE.md、.cursor/rules 等规则与自定义技能。安装与配置说明位于 docs 仓库，README 提供懒加载配置示例与故障排查流程（checkhealth、日志、minimal.lua）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议接入 Claude Code、Codex、Gemini CLI 等 CLI Agent
- 开箱支持 Anthropic、OpenAI、Gemini、Copilot、Ollama 等多家模型提供商，或自带适配器
- 内置 MCP 支持与提示词库、Slash Commands、自定义工作流
- 代码审查功能可对 Agent 生成的代码批准或拒绝

## 适用场景

- 在 Neovim 里直接与 LLM 聊天解答代码问题
- 用行内变换重构或生成代码片段
- 通过 ACP 在编辑器中驱动 Claude Code、Codex 等 CLI Agent
- 对 Agent 修改的代码进行审查并批准/拒绝

## 场景标签

`编码 Agent` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3:  A Neovim AI coding assistant for coding with LLMs (Anthropic, OpenAI, Gemini, Copilot and more) and AI agents. With
> L19: - :electric_plug: Support for LLMs from Anthropic, DeepSeek, Google Gemini, GitHub Copilot, Kimi, Mistral, Novita, 

## 星数曲线

```mermaid
xychart-beta
    title "olimorris/codecompanion.nvim 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6955 --> 7003
    line [6959, 6960, 6961, 6960, 6961, 6964, 6965, 6968, 6969, 6970, 6973, 6975, 6978, 6979, 6983, 6982, 6984, 6987, 6990, 6995, 6997, 6999]
```

2026-11-27 6,959 → 2026-12-26 6,999（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `86508ceeacce` · [字段定义](../../DATASET.md)*
