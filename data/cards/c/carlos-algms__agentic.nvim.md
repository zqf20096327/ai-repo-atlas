# carlos-algms/agentic.nvim

⭐ 677 · Lua · MIT · 推送 2026-12-22 · [GitHub](https://github.com/carlos-algms/agentic.nvim) · 个人维护

**Neovim 内的 AI Agent 聊天界面，对接任意 ACP 协议提供商**

以 Lua 编写的 Neovim 插件，通过实现 Agent Client Protocol（ACP）在编辑器内提供聊天界面。自身定位为接口层，实际的智能体由用户已在终端安装并登录的 ACP Provider CLI 承担，复用其认证、MCP 服务器、技能与子代理配置。支持会话在 Neovim 与终端间互换、中途切换提供商与模型、图片粘贴进上下文、工具调用的交互式审批与 diff 预览。要求 Neovim v0.11+，且用户需自行安装所选提供商的 CLI。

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

- 支持任意实现 ACP 的提供商：Claude、Gemini、Codex、OpenCode、Cursor Agent、Copilot、Cline、Goose 等
- 会话可在 Neovim 与终端之间互换恢复，由 ACP 提供商原生管理
- 复用终端已有的登录认证与 MCP/技能配置，无需 API key
- 工具调用审批系统与 diff 预览、@ 文件引用、slash 命令补全、多会话并行

## 适用场景

- 在 Neovim 编辑器内直接与 Claude/Gemini 等 coding agent 对话改代码
- 同一个智能体会话在终端和编辑器之间来回继续
- 为不同的 agent 任务并行运行多个独立聊天会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Agentic.nvim** brings your AI assistant to Neovim through the implementation
> L34: Works with **any** AI provider that implements the
> L177: - **ACP Provider CLI** - Install the CLI for any ACP-compatible provider of your

## 星数曲线

```mermaid
xychart-beta
    title "carlos-algms/agentic.nvim 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 666 --> 678
    line [667, 669, 670, 671, 670, 671, 673, 672, 673, 674, 675, 676, 677, 677]
```

2026-11-27 667 → 2026-12-26 677（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5f33ffe5dd30` · [字段定义](../../DATASET.md)*
