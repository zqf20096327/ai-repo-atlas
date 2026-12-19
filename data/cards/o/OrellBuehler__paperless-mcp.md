# OrellBuehler/paperless-mcp

⭐ 38 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/OrellBuehler/paperless-mcp) · [官网](https://www.npmjs.com/package/@orellbuehler/paperless-mcp) · 个人维护

**把 Paperless-ngx 暴露为 MCP 工具的 Rust 服务器**

Rust 编写的 Model Context Protocol 服务器，将 Paperless-ngx REST API 封装为 126 个工具，使 Claude 等 MCP 客户端能搜索、上传、标注和整理文档。提供 stdio（单用户）与 HTTP（多用户令牌认证）两种传输方式；可选启用基于 OpenAI 或 Ollama 嵌入、存于本地 sqlite-vec 的语义搜索，默认关闭。1.10 版从 TypeScript 重写为 Rust 原生二进制，支持 npx、cargo、预编译二进制与 Docker sidecar 四种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Paperless-ngx REST API 封装为 126 个 MCP 工具，覆盖文档、标签、信件人、邮件、分享链接等管理
- 可选语义搜索：OpenAI 或 Ollama 嵌入，向量存于本地 sqlite-vec，无需外部向量库
- HTTP 传输支持多用户，各用户用自身 Paperless 令牌认证且仅见自己的文档
- Rust 单二进制，README 内置与 Node.js 版的启动时间与内存对照表

## 适用场景

- 让 Claude 按自然语言检索、分类和批量标注自托管的 Paperless-ngx 文档库
- 为多人使用的 Paperless 实例部署带令牌认证的 HTTP MCP 服务
- 以 Docker sidecar 形式接入现有 Paperless-ngx compose 栈

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: Connect AI agents to Paperless-ngx. This Model Context Protocol server exposes the Paperless-ngx REST API as 126 too
> L11: Works with any MCP client: Claude Code, Claude Desktop, Ontheia, or your own agent.
> L16: - **Semantic search (optional)** — vector similarity search with OpenAI or Ollama embeddings, stored locally in sql

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/paperless-mcp 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 24 --> 38
    line [25, 26, 29, 31, 32, 33, 34, 35, 36, 37]
```

2026-11-20 25 → 2026-12-19 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a647de06f082` · [字段定义](../../DATASET.md)*
