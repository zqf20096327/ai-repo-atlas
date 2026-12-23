# carlos-algms/agentic.nvim

⭐ 675 · Lua · MIT · 推送 2026-12-22 · [GitHub](https://github.com/carlos-algms/agentic.nvim) · 个人维护

**Neovim 内的 AI Agent 聊天界面，经 ACP 协议接入多家 CLI**

基于 Agent Client Protocol (ACP) 的 Neovim 插件，在编辑器内提供 AI agent 聊天侧栏。插件本身只做界面与协议客户端，智能由外部 ACP provider CLI（Claude、Gemini、Codex、OpenCode、Cursor Agent 等）承担，复用终端已有配置、登录态、MCP 服务器与子 agent。支持会话在 Neovim 与终端间互换、会话中切换 provider 与模型、工具调用交互审批、diff 预览、图片粘贴、@ 文件补全与斜杠命令。要求 Neovim ≥0.11 且用户自行安装 ACP provider CLI。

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

- 兼容任何实现 Agent Client Protocol 的 provider
- 会话可在 Neovim 与终端间互换恢复，provider 原生管理会话
- 复用终端已有登录与配置（MCP 服务器、命令、skills、子 agent），无需 API key
- AI 工具调用交互审批系统与 diff 预览、图片/文件上下文添加

## 适用场景

- 在 Neovim 中不切终端直接与 Claude/Gemini 等 coding agent 对话
- 把当前文件或选中代码作为上下文交给 agent 处理
- 在编辑器内审批 agent 的文件修改并查看 diff
- 多任务并行运行多个独立聊天会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Agentic.nvim** brings your AI assistant to Neovim through the implementation
> L18: Agentic.nvim is the interface, your agent is the Brain. This plugin will use all
> L88: - **🔌 Any ACP Provider** - Works with any AI provider that implements the Agent

## 星数曲线

```mermaid
xychart-beta
    title "carlos-algms/agentic.nvim 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 664 --> 676
    line [665, 667, 669, 670, 671, 670, 671, 673, 672, 673, 674, 675]
```

2026-11-24 665 → 2026-12-23 675（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `876854fa61ec` · [字段定义](../../DATASET.md)*
