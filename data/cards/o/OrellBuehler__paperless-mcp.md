# OrellBuehler/paperless-mcp

⭐ 34 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/OrellBuehler/paperless-mcp) · [官网](https://www.npmjs.com/package/@orellbuehler/paperless-mcp) · 个人维护

**把 Paperless-ngx 文档库接入 AI 助手的 MCP 服务器（126 个工具）**

Rust 编写的 Model Context Protocol 服务器，将 Paperless-ngx REST API 封装为 126 个工具，供 Claude 等 MCP 客户端搜索、上传、标记和整理文档。核心工具覆盖文档增删改查、标签/通信人/文档类型/存储路径/自定义字段等元数据管理、批量编辑、邮件规则、分享链接与回收站。可选语义搜索基于 OpenAI 或 Ollama 嵌入，向量存储于本地 sqlite-vec，无需外部向量数据库。支持 stdio 与多用户 HTTP 传输，提供 npx、预编译二进制、Docker 镜像与源码编译四种安装方式；1.10 版由 TypeScript 重写为 Rust。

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

- 126 个工具完整覆盖 Paperless-ngx REST API（文档、标签、邮件、分享、回收站等）
- 可选语义搜索：OpenAI 或 Ollama 嵌入 + 本地 sqlite-vec 存储
- 单/多用户两种传输：stdio 或按用户 token 隔离的 HTTP
- 提供 npx、预编译二进制（Linux/macOS/Windows）、GHCR Docker 镜像与 cargo install

## 适用场景

- 让 Claude 通过对话搜索并整理 Paperless-ngx 里的发票和合同
- 批量给文档按内容打标签或自动分类收件箱
- 在家用服务器上以 Docker sidecar 方式自托管接入

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Connect AI agents to Paperless-ngx. This Model Context Protocol server exposes the Paperless-ngx REST API as 126 too
> L11: Works with any MCP client: Claude Code, Claude Desktop, Ontheia, or your own agent.

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/paperless-mcp 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-08"]
    y-axis "stars" 21 --> 35
    line [22, 23, 24, 25, 26, 29, 31, 32, 33, 34, 34]
```

2026-11-08 22 → 2026-12-08 34（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `faff3fabfe01` · [字段定义](../../DATASET.md)*
