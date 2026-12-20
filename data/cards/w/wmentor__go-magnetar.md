# wmentor/go-magnetar

⭐ 32 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制终端 AI 开发环境：聊天、执行命令与本地 RAG**

以 Go 编写的终端 AI 工具，分发为单个自包含二进制，无 Python/Node 等外部依赖。提供交互式 TUI 对话、直接执行 shell 命令（支持 Unix 管道）、将 15+ 格式文档索引到内置向量库（chromem）的本地 RAG、可复用的 SKILL.md 技能文件、子代理与 YAML 声明式工作流引擎。支持双向 MCP（客户端与服务器）、Confluence/JIRA/GitHub/GitLab 集成（默认关闭）、SMTP/Telegram/Slack 通知，并有密钥掩码等安全机制。Windows 需 WSL 或 Cygwin 运行。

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

- 单二进制内置向量库与纯 Go 文档解析器，支持 100% 本地离线运行
- 双向 MCP：可作服务器向 Claude Code、Cursor 等暴露工具，也可作客户端接入外部 MCP
- SKILL.md 技能文件与 YAML 声明式多步骤工作流引擎
- 内置 Confluence/JIRA/GitHub/GitLab/SSH/CVE 工具与自动密钥掩码

## 适用场景

- 在终端里与 OpenAI 兼容 LLM 对话并直接执行 shell 命令
- 把项目文档索引到本地知识库后基于自有内容问答
- 用 Ollama 实现数据不出本地的完全离线分析
- 对 PR 和代码进行审查分析，或总结 JIRA issue

## 场景标签

`AI 助手` `编码 Agent` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L9: - **Zero-dependency local RAG:** Embedded vector store (`chromem`) and pure-Go parsers for 15+ formats (`.pdf`, `.do
> L18: - **Index** — `/index <file|url>` adds documents to your RAG knowledge base; documents become immediately available

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 30, 31, 32, 32]
```

2026-11-21 29 → 2026-12-20 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5ce79ae8e119` · [字段定义](../../DATASET.md)*
