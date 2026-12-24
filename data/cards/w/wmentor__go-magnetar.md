# wmentor/go-magnetar

⭐ 32 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制终端 AI 开发环境：内置本地 RAG 与多 Agent**

以 Go 编写的单一自包含二进制终端 AI 代理环境，提供 TUI 对话、直接执行 shell 命令、内置向量数据库（chromem）的本地 RAG 索引、可复用 skill 文件、子 Agent 与 YAML 声明式 Flow 工作流。可对接任何 OpenAI 兼容 API（含 Ollama/LM Studio 本地推理），并以 MCP 服务器/客户端双向方式与 Claude Code、Cursor 等工具互操作。集成 Confluence、JIRA、GitHub、GitLab 与 Telegram/Slack/SMTP 通知，均默认关闭、按需启用。Windows 需经 WSL 或 Cygwin 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件二进制分发，编译内嵌 15+ 格式文档解析器与向量库
- 双向 MCP：可作服务器向 Claude Code/Cursor 暴露工具，也可作客户端接入外部 MCP
- YAML 声明式 Flow 引擎，支持阶段执行、动态子任务与人审节点
- AGENTS.md/CLAUDE.md 项目上下文自动注入系统提示词

## 适用场景

- 在终端中对话式完成代码评审与问题排查
- 将项目文档索引为本地知识库做离线问答
- 编排多 Agent 工作流执行研究与并行任务
- 对接 Confluence/JIRA 汇总工单与页面内容

## 场景标签

`编码 Agent` `AI 助手` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L9: - **Zero-dependency local RAG:** Embedded vector store (`chromem`) and pure-Go parsers for 15+ formats (`.pdf`, `.do
> L24: - **MCP support** — go-magnetar works both as an MCP (Model Context Protocol) server and as an MCP client: expose y

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-24"]
    y-axis "stars" 29 --> 33
    line [30, 31, 30, 31, 32, 32]
```

2026-11-25 30 → 2026-12-24 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ecc210318ad4` · [字段定义](../../DATASET.md)*
