# daniilperestoronin/ulmi

⭐ 4 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/daniilperestoronin/ulmi) · [官网](https://daniilperestoronin.github.io/ulmi/) · 个人维护

**终端里的开源 AI agent：用自然语言写代码与自动化任务**

以 TUI/CLI 形式运行的终端 AI agent，用于探索项目、编写代码、操作文件与自动化任务。关键机制包括：接入多种模型（OpenAI/Anthropic/Gemini/Ollama 本地模型及 OpenAI 兼容端点）、MCP 工具与可复用技能扩展、allow/ask/deny 权限模型控制 agent 可执行的动作。文档列出会话持久化与恢复、快照 undo/redo、任务队列等模块；项目声明处于活跃开发期，功能可能不稳定。采用 MIT 许可。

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

- 支持 OpenAI、Anthropic、Gemini、Ollama 本地模型及 OpenAI 兼容端点
- 通过 MCP 服务器与可复用 skills 扩展能力
- allow/ask/deny 权限模型控制 agent 动作
- 会话持久化/恢复与快照 undo/redo

## 适用场景

- 在终端用自然语言探索代码库并修改代码
- 接入本地模型在离线环境下运行 agent
- 通过 MCP 工具扩展自动化工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ulmi** (Universal Language Model Interface) is an open-source AI agent
> L9: and automate tasks with natural-language instructions. Connect your preferred
> L13: Supports OpenAI, Anthropic, Google Gemini, local models through Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "daniilperestoronin/ulmi 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d3c6166286a1` · [字段定义](../../DATASET.md)*
