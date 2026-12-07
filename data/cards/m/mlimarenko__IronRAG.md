# mlimarenko/IronRAG

⭐ 52 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mlimarenko/IronRAG) · 个人维护 · 中文 README

**团队与 AI 代理的自托管文档检索与有据问答系统**

自托管的文档知识系统：摄取文件、网页、API/MCP 来源后，在 PostgreSQL+pgvector 上构建嵌入、技术事实、实体与类型化关系的知识库，查询时经向量/词法/图/事实四路混合检索，产出带引用的 grounded answer。内置原生 MCP 服务器（32 个工具），兼容 Claude Desktop、Cursor 等客户端；LLM 各阶段经按用途绑定切换不同 provider。部署方式为 Docker Compose 或 Kubernetes Helm，多租户 IAM 含范围化令牌与审计日志。首次启动需凭据主密钥，install.sh 向导自动写入。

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

- 原生 MCP 服务器提供 32 个工具，覆盖文档、图、摄取、IAM 与 grounded_answer
- 类型化知识图与向量/词法/图/事实四路混合检索，块级引用
- 8 个绑定用途的 provider 无关模型配置，可按阶段切换模型
- Docker Compose 或 Helm 部署，数据留在自有服务器

## 适用场景

- 让团队在内网自托管文档问答，答案带引用可核查
- 把文档知识库通过 MCP 接入 Claude Desktop、Cursor 等代理客户端
- 对代码仓库与 Confluence 等连接器做持续摄取建图

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L49: - **Self-hosted runtime** — Docker Compose (PostgreSQL + pgvector, Redis, backend, worker, frontend) or Helm on Kub
> L51: - **Native MCP server** — 32 tools for documents, graph, web and connector ingest, IAM, and grounded `grounded_answ
> L52: - **Provider-agnostic AI** — OpenAI, DeepSeek, Qwen / DashScope, GPTunnel, OpenRouter, RouterAI, MiniMax, Ollama, L

## 星数曲线

```mermaid
xychart-beta
    title "mlimarenko/IronRAG 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-12-07"]
    y-axis "stars" 47 --> 53
    line [48, 51, 52, 52]
```

2026-11-07 48 → 2026-12-07 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fb920f856200` · [字段定义](../../DATASET.md)*
