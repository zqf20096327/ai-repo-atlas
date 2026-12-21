# carlos-algms/agentic.nvim

⭐ 673 · Lua · MIT · 推送 2026-12-20 · [GitHub](https://github.com/carlos-algms/agentic.nvim) · 个人维护

**Neovim 内的 AI Agent 聊天界面，兼容任意 ACP 提供方**

通过 Agent Client Protocol（ACP）将 AI agent 接入 Neovim 的 Lua 插件：插件本身是界面层，推理与配置由外部 ACP 兼容 CLI（Claude、Gemini、Codex、OpenCode、Cursor Agent、Copilot、Cline、Goose 等）承担，复用终端已有的登录认证、MCP 服务器、SKILLs 与子 agent 配置。功能覆盖会话在 Neovim 与终端间互通、会话中切换模型与提供方、文件与选区加入上下文、图片拖入、工具调用审批、diff 预览、斜杠命令补全与多并行会话。要求 Neovim ≥0.11 且自行安装提供方 CLI。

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

- 通过 ACP 协议支持任意兼容提供方，会话可在 Neovim 与终端间互通
- 会话中切换模型与提供方，保留聊天记录
- 工具调用交互式审批与 diff 预览（并排/行内）
- 复用终端已有认证与 MCP/SKILLs 配置，无需 API key

## 适用场景

- 在 Neovim 中直接与 Claude/Codex 等 agent 对话编辑代码
- 同时在多个任务上并行运行独立聊天会话
- 终端开始的会话切到编辑器继续，或反向接续

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Agentic.nvim** brings your AI assistant to Neovim through the implementation
> L18: Agentic.nvim is the interface, your agent is the Brain. This plugin will use all
> L176: - **Neovim** v0.11.0 or higher

## 星数曲线

```mermaid
xychart-beta
    title "carlos-algms/agentic.nvim 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 663 --> 674
    line [664, 665, 667, 669, 670, 671, 670, 671, 673, 672, 673, 673]
```

2026-11-22 664 → 2026-12-21 673（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `81e806e9f2f0` · [字段定义](../../DATASET.md)*
