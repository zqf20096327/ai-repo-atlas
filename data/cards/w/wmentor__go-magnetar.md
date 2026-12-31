# wmentor/go-magnetar

⭐ 34 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**终端 AI 开发环境：单二进制含 RAG、技能与多 Agent**

用 Go 编写的终端 AI 开发环境，以单个自包含二进制分发，无外部依赖。核心能力：内置向量库（chromem）与 15+ 格式纯 Go 解析器的零依赖本地 RAG、双向 MCP（可作客户端与服务端）、TUI 与直接 shell 执行混合交互、可复用技能文件、YAML 声明式 Flow 编排、多子 Agent（编码/审查/安全扫描/研究），以及 Confluence、JIRA、GitHub、GitLab、SSH、CVE 集成（默认关闭）。通过 OpenAI 兼容 API 接入 LLM，支持 Telegram/Slack/SMTP 通知。Windows 需 WSL 或 Cygwin 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制含嵌入向量库与 15+ 格式解析器，支持配合 Ollama 全离线运行
- 双向 MCP：既作服务端暴露工具，也作客户端连接外部 MCP 服务器
- ACP 服务端模式，可被 Zed、Neovim、JetBrains 插件等驱动
- YAML 声明式 Flow 引擎编排多步 Agent 工作流

## 适用场景

- 在终端里通过对话审查 PR、分析代码质量
- 把项目文档索引进本地知识库后做问答
- 对接 JIRA/Confluence 自动摘要工单与编辑页面
- 用 Ollama 全离线处理敏感文档，数据不出本机

## 场景标签

`多智能体` `工作流自动化` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L9: - **Zero-dependency local RAG:** Embedded vector store (`chromem`) and pure-Go parsers for 15+ formats (`.pdf`, `.do
> L24: - **MCP support** — go-magnetar works both as an MCP (Model Context Protocol) server and as an MCP client: expose y

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-12-02 31 → 2026-12-31 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `37cde05c581d` · [字段定义](../../DATASET.md)*
