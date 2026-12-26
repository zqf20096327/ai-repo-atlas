# arabold/docs-mcp-server

⭐ 2,001 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/arabold/docs-mcp-server) · [官网](https://grounded.tools) · 个人维护

**为 AI 编码助手提供版本匹配的文档检索 MCP 服务器**

面向 AI 编码助手的文档索引服务：从网站、GitHub 仓库、npm/PyPI 包与本地文件夹抓取文档，按库版本分别存储，通过 MCP 协议、命令行与 Web UI 提供全文与可选向量检索，使助手基于文档而非记忆回答。运行在本机，索引存于本地 SQLite；向量检索可接 OpenAI、Ollama、Gemini 等嵌入提供方，配本地模型时数据不离开本机。需 Node.js 22.14+ 或 Docker；支持 Helm/Kubernetes 部署与 OAuth2/OIDC 认证。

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

- 按库版本分别存储文档索引，检索定位到项目所用版本
- 支持网页、GitHub、npm、PyPI、本地文件夹与 ZIP/TAR 归档，可读 HTML/PDF/Office/EPUB/Notebook 等格式
- 通过 MCP（stdio 或 Streamable HTTP）服务任意 MCP 客户端，另提供 CLI 与 Web UI
- llms.txt 感知的网页抓取与检索质量基准工具

## 适用场景

- 让 Cursor/Claude Code 等 MCP 客户端基于项目所用版本的官方文档回答
- 为编码 agent 提供可脚本化的文档索引与检索 CLI
- 本地部署文档知识库，配合本地嵌入模型保持数据在本机

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Grounded Docs gives your AI coding assistant a documentation index that matches the library versions you use. It fet
> L5: It is an open-source alternative to Context7, Nia and Ref.Tools.
> L16: - Works with any MCP client, over stdio or Streamable HTTP.

## 星数曲线

```mermaid
xychart-beta
    title "arabold/docs-mcp-server 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1913 --> 2009
    line [1921, 1922, 1923, 1924, 1926, 1931, 1934, 1938, 1942, 1946, 1949, 1955, 1959, 1962, 1968, 1970, 1978, 1979, 1981, 1985, 1989, 1994, 1998, 2001, 2001]
```

2026-11-27 1,921 → 2026-12-26 2,001（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `d82c17c22069` · [字段定义](../../DATASET.md)*
