# toolsdk-ai/toolsdk-mcp-registry

⭐ 971 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/toolsdk-ai/toolsdk-mcp-registry) · [官网](https://toolsdk.ai) · 组织维护

**面向 AI 应用开发者的 MCP 服务器注册表与网关**

由 ToolSDK.ai 维护的 MCP 服务器注册表与自托管网关：收录 7193 个 MCP 服务器的结构化 JSON 配置与工具元数据，按类别组织；提供 Docker Compose 部署的 HTTP API 与 MCP Gateway，将本地 STDIO 包与远程 Streamable HTTP 服务器统一桥接给 MCP 客户端，内置沙箱执行（Sandock/Daytona/E2B/boxd）与 OAuth 2.1 代理。注册表数据可通过 GitHub Pages JSON 索引或 npm 包读取，社区可提交服务器条目。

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

- 收录 7193 个 MCP 服务器的结构化 JSON 配置与工具元数据
- 自托管 MCP Gateway，经 /mcp/<registry-key> 桥接 STDIO 与 Streamable HTTP
- 沙箱隔离执行工具，支持 Sandock、Daytona、E2B、boxd
- 注册表索引可经 JSON 端点或 npm 包 @toolsdk.ai/registry 读取

## 适用场景

- 为 AI 应用查找并接入现成的 MCP 服务器
- 自托管一个统一的 MCP 网关供开发环境客户端调用工具
- 基于注册表 JSON 构建自己的目录或发现服务
- 提交自己开发的 MCP 服务器以获得索引与徽章

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L148: - **Structured Registry** - 7193 MCP servers organized by category, with reusable JSON configurations and tool met
> L150: - **Unified Gateway** - Access local STDIO and remote Streamable HTTP tools through an HTTP API or a standard MCP 

## 星数曲线

```mermaid
xychart-beta
    title "toolsdk-ai/toolsdk-mcp-registry 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 366 --> 1026
    line [421, 440, 469, 485, 493, 507, 544, 573, 596, 611, 620, 632, 644, 675, 689, 702, 716, 743, 766, 788, 800, 817, 840, 864, 924, 949, 971]
```

2026-12-03 421 → 2027-01-01 971（+550）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `33363a1bd3e0` · [字段定义](../../DATASET.md)*
