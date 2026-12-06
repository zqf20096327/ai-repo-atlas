# lirantal/awesome-mcp-best-practices

⭐ 87 · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/lirantal/awesome-mcp-best-practices) · 个人维护

**面向 MCP Server/Client 开发者的最佳实践清单**

一份策展性质的 Model Context Protocol 最佳实践清单，聚焦构建 MCP Server 与 Client 的开发规范。目前覆盖 Server 侧内容：工具命名规范（camelCase 优先）、工具描述编写标准、别名声明、避免 Not Found 响应、服务器指令编写、抽象服务器能力的架构原则、避免 API 1:1 映射到工具、Docker 容器化部署与服务器安全（参数校验、依赖漏洞扫描）。Client 章节标注为 TBD 未完成，部分小节含待补代码示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP Server 工具命名/描述/别名规范及正反示例代码
- 安全实践：allowlist 校验、最小权限、依赖漏洞扫描与 SBOM 合规
- Docker 容器化部署指南与示例 Dockerfile
- 避免将 REST/GraphQL API 1:1 映射为工具的架构建议

## 适用场景

- 开发 MCP Server 时查阅工具命名与描述规范
- 上线 MCP Server 前按安全清单检查参数校验与依赖漏洞
- 将 MCP Server 打包为 Docker 容器统一部署环境

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated and opinionated list of awesome Model Context Protocol (MCP) best practices as they pertain to building MC
> L26: // TBD
> L5: ## MCP Servers

## 星数曲线

```mermaid
xychart-beta
    title "lirantal/awesome-mcp-best-practices 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-12-03", "2026-12-06"]
    y-axis "stars" 84 --> 88
    line [85, 87, 86, 87, 87]
```

2026-11-06 85 → 2026-12-06 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `85f55208e6bd` · [字段定义](../../DATASET.md)*
