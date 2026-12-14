# toolsdk-ai/toolsdk-mcp-registry

⭐ 620 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**MCP 服务器注册表与网关：发现、接入并执行 MCP 工具**

企业级 MCP Registry & Gateway：收录 6463 个 MCP 服务器的结构化 JSON 配置与工具元数据，提供统一网关把本地 STDIO 与远程 Streamable HTTP 服务器桥接为标准 MCP 端点，通过 HTTP API 完成服务器检查、工具发现与执行。支持 OAuth 2.1 代理、沙箱隔离执行（Sandock/Daytona/E2B）、联合发现（本地条目加官方 MCP Registry），并发布 JSON 索引与 npm 包供构建目录与集成。Docker Compose 一键部署，含 Meilisearch 与 OpenAPI 文档。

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

- 收录 6463 个 MCP 服务器的结构化 JSON 配置与工具元数据
- 统一网关桥接 STDIO 与 Streamable HTTP 服务器到 MCP 客户端
- OAuth 2.1 代理与沙箱隔离执行（Sandock/Daytona/E2B）
- 发布 JSON 索引与 npm 包 @toolsdk.ai/registry 供集成

## 适用场景

- 为 AI 应用查找并集成经过验证的 MCP 服务器
- 自托管 MCP 网关统一管理内部与第三方工具
- 基于公开 JSON 索引构建自己的 MCP 目录或发现服务
- 把自己的 MCP 服务器提交到社区目录获取曝光

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 6463 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 207 --> 647
    line [243, 253, 266, 273, 283, 293, 298, 303, 312, 333, 346, 365, 369, 380, 395, 421, 440, 469, 485, 493, 507, 544, 573, 596, 611]
```

2026-11-15 243 → 2026-12-14 611（+368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `221a809cb9de` · [字段定义](../../DATASET.md)*
