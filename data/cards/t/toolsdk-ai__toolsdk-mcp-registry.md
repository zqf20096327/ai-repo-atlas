# toolsdk-ai/toolsdk-mcp-registry

⭐ 800 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**给 AI 应用开发者用的 MCP 服务器注册表与统一网关**

收录 6620 个 MCP 服务器的结构化 JSON 注册表，可自部署的 MCP Gateway 将本地 STDIO 包与远程 Streamable HTTP 服务器桥接为标准 MCP 端点供客户端连接。提供 HTTP API 检索/发现/执行工具、OAuth 2.1 代理授权、经 Sandock/Daytona/E2B 的沙箱隔离执行，以及联邦发现（本地条目+官方 MCP Registry）。注册表索引可经 GitHub Pages JSON、npm 包或托管 API 读取，含 Vercel AI SDK 工具适配。Docker Compose 一键部署，MIT 许可。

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

- 6620 个 MCP 服务器的结构化 JSON 注册表，按类别组织并含工具元数据
- 自部署统一网关：/mcp/<registry-key> 暴露 STDIO 与远程服务器给 MCP 客户端
- HTTP API 支持检查服务器、发现工具与执行工具，附 OpenAPI 文档
- OAuth 2.1 代理与 Sandock/Daytona/E2B 沙箱隔离执行

## 适用场景

- 为自己的 AI 应用查找并接入现成的 MCP 工具
- 私有化部署一个 MCP 网关统一管理内部与外部工具
- 把注册表 JSON 索引用于构建目录或发现服务
- 向社区提交自己的 MCP 服务器获得索引与徽章

## 场景标签

`精选清单` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Discover MCP servers. Connect AI applications. Execute tools through one gateway.
> L148: - **Structured Registry** - 6620 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 265 --> 835
    line [312, 333, 346, 365, 369, 380, 395, 421, 440, 469, 485, 493, 507, 544, 573, 596, 611, 620, 632, 644, 675, 689, 702, 716, 743, 766, 788]
```

2026-11-25 312 → 2026-12-24 788（+476）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `afaa6ca00b72` · [字段定义](../../DATASET.md)*
