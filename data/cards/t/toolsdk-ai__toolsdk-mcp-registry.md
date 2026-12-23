# toolsdk-ai/toolsdk-mcp-registry

⭐ 766 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**MCP 服务器注册表与网关：发现 MCP 服务并通过统一网关执行工具**

提供 6620 个 MCP 服务器的结构化 JSON 注册表，以及可自托管的 MCP Gateway：通过 HTTP API 检查服务器、发现工具并执行调用，将本地 STDIO 包与远程 Streamable HTTP 服务器桥接为标准 MCP 端点供 MCP 客户端连接。支持 OAuth 2.1 代理、Sandbox 隔离执行（Sandock/Daytona/E2B）、本地与官方 MCP Registry 的联合发现。部署方式为 Docker Compose（含 Meilisearch），亦提供 npm 包与公开 JSON 索引读取目录。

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

- 6620 个 MCP 服务器的结构化 JSON 注册表与分类目录
- 统一网关将 STDIO 与 Streamable HTTP 工具桥接为 MCP 端点
- OAuth 2.1 代理与沙箱隔离工具执行
- 提供 HTTP API、npm 包与公开 JSON 索引三种读取方式

## 适用场景

- 为 AI 应用查找并接入 MCP 工具
- 自托管一个统一的 MCP 网关管理工具调用
- 构建基于 MCP 目录的发现服务或集成

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 
> L148: - **Structured Registry** - 6620 MCP servers organized by category, with reusable JSON configurations and tool met

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 257 --> 812
    line [303, 312, 333, 346, 365, 369, 380, 395, 421, 440, 469, 485, 493, 507, 544, 573, 596, 611, 620, 632, 644, 675, 689, 702, 716, 743, 766]
```

2026-11-24 303 → 2026-12-23 766（+463）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `594950856158` · [字段定义](../../DATASET.md)*
