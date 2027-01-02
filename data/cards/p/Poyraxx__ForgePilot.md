# Poyraxx/ForgePilot

⭐ 10 · JavaScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/Poyraxx/ForgePilot) · 个人维护

**面向本地与云端模型的桌面 Agent 编码工作区**

基于 Electron 的桌面 Agent 工作区，提供 Codex/Cursor 风格对话界面、多提供商运行时、内置文件与终端工具、MCP 支持及网络研究工具。核心机制：模型不支持原生工具调用时，通过模拟 agent envelope 运行工具并延续同一工作流。支持 AGENTS.md 项目指令与三个技能目录发现、build/plan/research 三种 agent 模式、工作区权限分级（read_only/ask/full_access）。文档摄取依赖 Python 3 及其 requirements-docs.txt 依赖包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不支持原生工具调用的模型可通过模拟 envelope 运行工具
- 内置 11 个工具（文件读写/补丁/搜索/run_command/web_search 等）与 stdio MCP 服务器支持
- AGENTS.md 项目指令加载与 .agents/.claude/.opencode 技能目录发现
- Windows/macOS/Linux 多平台打包（portable/dmg/AppImage/deb）

## 适用场景

- 让本地小模型也能执行文件编辑、终端命令与网页研究等 agent 工作流
- 在桌面上同时接入 Ollama、OpenAI、Anthropic 等多个提供商
- 用 MCP 服务器扩展 agent 可用工具
- 对 PDF、docx、xlsx 等文档做摄取并在对话中复用附件

## 场景标签

`编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L3: ForgePilot is an Electron desktop agent workspace for local and hosted LLMs. It provides a Codex/Cursor-style chat U
> L5: The core design goal is simple: even if a model does not support native tool calling, the app can still run tools th
> L76: - Multi-provider runtime

## 星数曲线

```mermaid
xychart-beta
    title "Poyraxx/ForgePilot 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `70032b2cf06f` · [字段定义](../../DATASET.md)*
