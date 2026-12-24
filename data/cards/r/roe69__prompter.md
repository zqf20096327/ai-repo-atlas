# roe69/prompter

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/roe69/prompter) · [官网](https://roe69.github.io/prompter/) · 个人维护

**给开发者的 AI 编码 agent 桌面客户端：统一管理与控制指令**

基于 Electron 的桌面应用，把 Claude Code、Codex CLI、Gemini CLI 及 API/本地模型集中在同一窗口运行。核心机制：每个会话可自选系统提示词（CLI 默认、预设八套或自定义），提供聊天与终端双视图、逐会话成本与套餐额度统计、实时更新的 Git 视图、内置 MCP server 与自动更新。以安装包形式分发于 Windows、macOS、Linux，MIT 许可，单一自包含应用无需本地端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话选择系统提示词，可在会话中途切换
- 聊天与终端双视图驱动多个编码 CLI，agent 间可移交任务
- GitHub Desktop 风格 Git 视图随 agent 工作实时更新
- 逐会话成本与套餐额度统计，内置 MCP server

## 适用场景

- 在一个窗口统一管理多个编码 agent 会话
- 为不同任务切换不同的系统提示词策略
- 编码时同步查看 agent 产生的 Git 变更并提交推送
- 追踪每个对话消耗的 API 成本与套餐额度

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: Run Claude Code, Codex CLI, Gemini CLI and API or local models in one window.
> L81: - **Built-in MCP server**, so the agent can use those panes too, and any AI

## 星数曲线

```mermaid
xychart-beta
    title "roe69/prompter 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c2ea7f371b36` · [字段定义](../../DATASET.md)*
