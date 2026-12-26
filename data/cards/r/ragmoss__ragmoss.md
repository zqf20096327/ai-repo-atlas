# ragmoss/ragmoss

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ragmoss/ragmoss) · [官网](https://ragmoss.github.io/ragmoss/) · 个人维护

**自托管 RAG MCP 服务：供本地 AI agent 存取与检索知识**

Ragmoss 是一个面向本地运行 LLM 的自托管 RAG 服务，通过 MCP 协议向 pi、Claude Code、Cursor 等 AI agent 提供知识存储与检索。数据存于自有的 Qdrant 与 SQLite 文件，无注册、无 SaaS；SQLite 为唯一事实来源（用户、令牌、共享、审计），Qdrant 存向量。支持混合检索（dense+BM25 经 RRF 融合）、按 space 分类、带确认机制的文档共享与按用户令牌隔离的服务端可见性控制。嵌入服务为外部组件（vLLM、TEI 或 Ollama），按 URL 配置。预构建 Docker 镜像发布于 GHCR，附带用户与管理员 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器（FastMCP，streamable HTTP）+ 按用户 Bearer 令牌与作用域控制
- 混合检索：dense 嵌入 + Qdrant BM25，RRF 融合
- SQLite 为事实来源 + Qdrant 向量存储，数据完全自持
- 文件摄取支持 PDF（含页码）、docx、epub、html 等格式

## 适用场景

- 本地运行 LLM 时让 agent 语义检索自己的笔记与文档
- 多人共用一台服务器但互相隔离知识库，按需共享文档
- 摄取 PDF 论文等文件并保留页码供检索

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  Self-hosted RAG for local AI agents.
> L15: `Ragmoss` is a small RAG service that AI agents (pi, Claude Code,
> L20: It is built for people who run their own LLM locally and do not

## 星数曲线

```mermaid
xychart-beta
    title "ragmoss/ragmoss 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9314197808a7` · [字段定义](../../DATASET.md)*
