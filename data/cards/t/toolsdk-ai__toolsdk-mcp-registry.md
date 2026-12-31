# toolsdk-ai/toolsdk-mcp-registry

⭐ 949 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**面向 AI 应用的 MCP 服务器注册表与统一网关**

提供 MCP 服务器的结构化 JSON 注册表（收录 7110 个条目，按类别组织）与可自部署的 MCP Gateway：通过 HTTP API 检查服务器、发现工具并执行调用，将本地 STDIO 包与远程 Streamable HTTP 服务器桥接到 `/mcp/<registry-key>` 端点。支持 OAuth 2.1 代理、沙箱隔离执行（Sandock/Daytona/E2B）、联合发现（本地条目与官方 MCP Registry），以 Docker Compose 部署，内置 Meilisearch 与 OpenAPI 文档；条目提交需 Star 仓库。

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

- 7110 个 MCP 服务器的结构化 JSON 注册表与公开索引
- 统一网关桥接 STDIO 与 Streamable HTTP，暴露标准 MCP 端点
- OAuth 2.1 代理与沙箱隔离工具执行
- npm 包与公开 JSON 端点提供目录数据，含 Vercel AI SDK 工具适配

## 适用场景

- 为 AI 应用查找并接入 MCP 服务器
- 自托管网关统一管理多个 MCP 工具的发现与调用
- 将自己的 MCP 服务器提交到公共目录

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: **The Enterprise MCP Registry & Gateway.**
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 340 --> 1004
    line [395, 421, 440, 469, 485, 493, 507, 544, 573, 596, 611, 620, 632, 644, 675, 689, 702, 716, 743, 766, 788, 800, 817, 840, 864, 924, 949]
```

2026-12-02 395 → 2026-12-31 949（+554）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5c4377a81f38` · [字段定义](../../DATASET.md)*
