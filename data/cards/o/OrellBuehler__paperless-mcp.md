# OrellBuehler/paperless-mcp

⭐ 40 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OrellBuehler/paperless-mcp) · [官网](https://www.npmjs.com/package/@orellbuehler/paperless-mcp) · 个人维护

**把 Paperless-ngx 文档管理接入 AI agent 的 MCP 服务器**

将 Paperless-ngx 的 REST API 封装为 135 个 MCP 工具，使 Claude Code、Claude Desktop 等 MCP 客户端能搜索、上传、打标签和整理文档；可选开启基于 OpenAI 或 Ollama 嵌入的本地语义搜索（sqlite-vec 存储）。1.10 起由 TypeScript 重写为 Rust 单二进制，支持 npx、cargo install、预编译二进制与 Docker HTTP sidecar 四种部署方式，单用户走 stdio，多用户走 HTTP 并按用户 token 隔离文档可见性。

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

- 将 Paperless-ngx REST API 暴露为 135 个 MCP 工具，覆盖搜索/上传/批量编辑/标签/邮件等
- 可选本地语义搜索：OpenAI 或 Ollama 嵌入 + sqlite-vec，无需外部向量数据库
- Rust 单二进制：README 给出启动 4 ms、内存约 9 MB 的对比数据
- 多用户 HTTP 传输按各自 Paperless token 认证并隔离文档

## 适用场景

- 让 Claude 按自然语言查找发票并自动打标签、归档
- 让 agent 检查收件箱中缺少对应人或文档类型的文档
- 对整个文档库做无关键词匹配的语义检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Connect AI agents to Paperless-ngx. This Model Context Protocol server exposes the Paperless-ngx REST API as 135 too
> L11: Works with any MCP client: Claude Code, Claude Desktop, Ontheia, or your own agent.
> L16: - **Semantic search (optional)** — vector similarity search with OpenAI or Ollama embeddings, stored locally in sql

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/paperless-mcp 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 41
    line [26, 29, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40]
```

2026-11-25 26 → 2026-12-24 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5e934ba0de17` · [字段定义](../../DATASET.md)*
