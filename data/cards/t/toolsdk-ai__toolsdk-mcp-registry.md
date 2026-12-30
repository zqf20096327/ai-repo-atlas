# toolsdk-ai/toolsdk-mcp-registry

⭐ 924 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**面向 AI 开发者的 MCP 服务器注册表与网关**

提供 MCP 服务器的结构化 JSON 注册表（收录 7030 个服务器，按类别组织）与可自托管的 MCP Gateway：通过 HTTP API 检查服务器、发现工具并执行调用，将本地 STDIO 与远程 Streamable HTTP 服务器桥接到 MCP 客户端端点。内置 OAuth 2.1 代理、沙箱执行（对接 Sandock/Daytona/E2B）、Meilisearch 搜索与 OpenAPI 文档；发布 JSON 索引与 npm 包供构建目录和集成，包含 Vercel AI SDK 适配示例。Docker Compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7030 个 MCP 服务器的结构化 JSON 注册表与发布索引
- 统一网关：HTTP API 与标准 MCP 端点访问 STDIO/Streamable HTTP 工具
- OAuth 2.1 代理与沙箱隔离执行（Sandock/Daytona/E2B）
- Docker Compose 自托管部署，含 Meilisearch 与 OpenAPI 文档

## 适用场景

- 为 AI 应用查找并接入经过验证的 MCP 服务器
- 自托管网关统一管理团队内部的 MCP 工具调用
- 基于公开 JSON 索引构建自己的 MCP 目录或发现服务

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 7030 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 326 --> 978
    line [380, 395, 421, 440, 469, 485, 493, 507, 544, 573, 596, 611, 620, 632, 644, 675, 689, 702, 716, 743, 766, 788, 800, 817, 840, 864, 924]
```

2026-12-01 380 → 2026-12-30 924（+544）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e2cc664de2b4` · [字段定义](../../DATASET.md)*
