# wmentor/go-magnetar

⭐ 34 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制终端 AI 开发环境：RAG 知识库 + 多 agent**

以单个 Go 二进制分发的终端 AI 开发环境，内置嵌入式向量库（chromem）与纯 Go 文档解析器（15+ 格式），支持将文档与网页索引进本地 RAG 知识库并做基于自有内容的问答；提供 TUI 交互、直连 shell 命令、可复用 skill 文件、专用子 agent 与 YAML 声明式工作流。支持双向 MCP（客户端/服务器）与 ACP 协议，可接 Confluence、JIRA、GitHub、GitLab，通过任何 OpenAI 兼容 API 使用 LLM，Windows 需 WSL 或 Cygwin。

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

- 零依赖本地 RAG：嵌入式向量库与纯 Go 解析器编译进单一二进制
- 双向 MCP：可作为服务器向 Claude Code、Cursor 等暴露工具，也可作为客户端接外部 MCP
- TUI 内 shell 命令直接执行，不消耗 LLM 往返，支持 Unix 管道
- YAML 声明式 Flows 编排多 agent 执行图

## 适用场景

- 离线环境下用 Ollama 对敏感文档做本地 RAG 问答
- 让 agent 审查 PR、分析代码质量
- 汇总 JIRA issue、编辑 Confluence 页面
- 把本地知识库作为 MCP server 暴露给其他编辑器

## 场景标签

`RAG` `文档解析` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L9: - **Zero-dependency local RAG:** Embedded vector store (`chromem`) and pure-Go parsers for 15+ formats (`.pdf`, `.do

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-12-04 31 → 2027-01-02 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `03010a8e638c` · [字段定义](../../DATASET.md)*
