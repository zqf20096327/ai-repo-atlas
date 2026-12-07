# toolsdk-ai/toolsdk-mcp-registry

⭐ 493 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护 · 中文 README

**MCP 服务器注册表与统一网关，供 AI 应用发现并调用工具**

自托管的 MCP Registry 与 Gateway：收录 6275 个 MCP 服务器的结构化 JSON 配置与工具元数据，按类别组织目录。提供 Docker Compose 一键部署，包含 HTTP API、MCP Gateway 与 Meilisearch；网关将本地 STDIO 包与远程 Streamable HTTP 服务器统一暴露在 /mcp/<registry-key> 端点供 MCP 客户端连接。支持 OAuth 2.1 代理、沙箱执行（Sandock/Daytona/E2B）、联邦发现（本地与官方 MCP Registry），并通过 npm 包、公开 JSON 索引与托管 API 供集成，含 Vercel AI SDK 适配器。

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

- 6275 个 MCP 服务器的结构化 JSON 注册表与分类目录
- 统一网关：STDIO 与 Streamable HTTP 经 HTTP API 或标准 MCP 端点访问
- OAuth 2.1 代理与沙箱隔离执行（Sandock/Daytona/E2B）
- npm 包 @toolsdk.ai/registry 与公开 JSON 索引提供注册表数据

## 适用场景

- 为 AI 应用查找并接入现成的 MCP 工具
- 自托管 MCP 网关统一管理内部与外部工具
- 基于公开 JSON 索引构建自己的 MCP 目录/发现服务
- 向社区目录提交自己的 MCP 服务器

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 6275 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 172 --> 522
    line [201, 227, 232, 233, 234, 235, 243, 253, 266, 273, 283, 293, 298, 303, 312, 333, 346, 365, 369, 380, 395, 421, 440, 469, 485, 493]
```

2026-11-07 201 → 2026-12-07 493（+292）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2849f87d234b` · [字段定义](../../DATASET.md)*
