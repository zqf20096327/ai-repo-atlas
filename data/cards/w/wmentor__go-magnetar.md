# wmentor/go-magnetar

⭐ 31 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**开发者的 AI 智能终端 CLI：聊天、执行命令并支持 RAG**

以单一独立二进制分发的智能终端（智能 shell），提供交互式 REPL 聊天、上下文自动压缩、技能文件定制、子 agent 派生及本地向量库 RAG 索引。支持任意 OpenAI 兼容 LLM（含本地 Ollama/lm-studio），内置文件读写、shell 执行（含安全防护）、网页抓取、web 搜索、SSH、CVE 查询等工具，以及 Confluence/JIRA/GitHub/GitLab 可选集成；可作为 MCP 服务器运行。Windows 需 WSL 或 Cygwin。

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

- 单一自包含二进制，无外部依赖，下载即用
- RAG 知识库：内置 Chromem 或可选 Qdrant 持久化存储
- SKILL.md 技能文件与 AGENTS.md/CLAUDE.md 项目上下文
- 安全机制：危险命令拦截、只读模式、敏感数据掩码

## 适用场景

- 在同一终端中混合使用聊天与 shell 命令
- 将本地文档或网页索引进知识库进行问答
- 接入 Confluence/JIRA 抓取内容供 agent 使用
- 以 MCP 服务器形式对外提供文件读取与知识库操作能力

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: An AI smart shell with an integrated knowledge base and customizable skills. A single standalone binary with everyth
> L9: - **Index** — `/index <file|url>` adds documents to your RAG knowledge base; documents become immediately available 
> L14: - **MCP mode** — run as an MCP (Model Context Protocol) server for advanced file reading, URL context fetching, kno

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-09"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 30, 31, 31]
```

2026-11-10 29 → 2026-12-09 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3fce89d53e5d` · [字段定义](../../DATASET.md)*
