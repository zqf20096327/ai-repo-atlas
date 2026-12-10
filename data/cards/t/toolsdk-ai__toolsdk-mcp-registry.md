# toolsdk-ai/toolsdk-mcp-registry

⭐ 544 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**面向开发者的 MCP 服务器注册表与统一网关**

收录 6352 个 MCP 服务器的结构化 JSON 注册表，配套可自托管的 MCP Gateway：通过 HTTP API 或标准 MCP 端点统一访问本地 STDIO 与远程 Streamable HTTP 工具，内置沙箱执行（Sandock/Daytona/E2B）、OAuth 2.1 代理与 Meilisearch 搜索。提供 Docker Compose 一键部署、npm 包读取注册表数据、Vercel AI SDK 适配器，以及社区提交与徽章机制。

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

- 6352 个 MCP 服务器的结构化 JSON 配置与工具元数据
- 统一网关桥接 STDIO 与 Streamable HTTP 服务器
- 沙箱隔离执行与 OAuth 2.1 授权代理
- Docker Compose 自托管部署，含 HTTP API 与 OpenAPI 文档

## 适用场景

- 为 AI 应用查找并接入 MCP 工具
- 自托管私有 MCP 网关管理内部与公开服务器
- 构建基于注册表数据的目录或发现服务

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 6352 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 201 --> 575
    line [232, 233, 234, 235, 243, 253, 266, 273, 283, 293, 298, 303, 312, 333, 346, 365, 369, 380, 395, 421, 440, 469, 485, 493, 507, 544]
```

2026-11-11 232 → 2026-12-10 544（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `88bd32632df4` · [字段定义](../../DATASET.md)*
