# toolsdk-ai/toolsdk-mcp-registry

⭐ 469 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护 · 中文 README

**面向开发者的 MCP 服务器注册表与统一执行网关**

自托管的 MCP Registry 与 Gateway：收录 6173 个 MCP 服务器的结构化 JSON 配置与工具元数据，通过统一 HTTP API 或标准 MCP 端点桥接本地 STDIO 包与远程 Streamable HTTP 服务器；内置沙箱执行（Sandock/Daytona/E2B）、OAuth 2.1 代理与 Meilisearch，支持 Docker Compose 一键部署，并提供 npm 包、公开 JSON 索引与 Vercel AI SDK 适配器供应用集成。目录贡献采取 PR 提交制，未验证条目与已验证（validated）条目分级展示。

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

- 6173 个 MCP 服务器的结构化 JSON 注册表，按类别组织
- 统一网关：一个 HTTP API/标准 MCP 端点执行 STDIO 与远程服务器工具
- 沙箱隔离执行（Sandock、Daytona、E2B）与 OAuth 2.1 代理
- Docker Compose 自托管部署，含 Meilisearch 与 OpenAPI 文档

## 适用场景

- 为 AI 应用发现并接入 MCP 服务器工具
- 自托管私有 MCP 网关统一管理内部工具
- 构建 MCP 目录/发现服务时直接消费公开 JSON 索引
- 将自己的 MCP 服务器提交到社区目录获取曝光

## 场景标签

 · 领域:LLM 基础设施/MCP 生态

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 6173 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 175 --> 495
    line [207, 201, 227, 232, 233, 234, 235, 243, 253, 266, 273, 283, 293, 298, 303, 312, 333, 346, 365, 369, 380, 395, 421, 440, 469]
```

2026-11-02 207 → 2026-12-05 469（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `711b2080fb58` · [字段定义](../../DATASET.md)*
