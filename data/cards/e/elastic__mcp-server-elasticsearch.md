# elastic/mcp-server-elasticsearch

⭐ 752 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/elastic/mcp-server-elasticsearch) · [官网](https://www.elastic.co/elasticsearch) · 组织维护

**连接 AI agent 与 Elasticsearch 数据的 MCP 服务器**

官方提供的 MCP 服务器，以 Docker 容器镜像分发，将 AI agent 接入 Elasticsearch 集群，使 agent 能通过自然语言查询、分析与检索索引数据而无需自建 API。支持 stdio 与 streamable-HTTP 两种协议，通过环境变量配置集群地址与 API key/用户名密码认证，提供 list_indices、get_mappings、search、esql、get_shards 五个工具。凭据仅存于环境变量，容器不在本地持久化数据。README 声明该项目已弃用，仅接收关键安全更新，由 Elastic Agent Builder MCP endpoint 接替。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个 MCP 工具：list_indices/get_mappings/search/esql/get_shards
- 支持 stdio 与 streamable-HTTP 两种协议及健康检查端点
- 支持 API key 与用户名密码两种认证方式
- 以 Docker 容器镜像分发（AWS Marketplace/docker.elastic.co）

## 适用场景

- 让 Claude Desktop、Cursor 等 MCP 客户端用自然语言查询 Elasticsearch 索引
- 通过 ES|QL 与 query DSL 让 agent 分析集群数据
- 在 AWS 环境中为 AI agent 部署数据访问通道

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: The Elasticsearch MCP Server connects your AI agents to Elasticsearch data using the Model Context Protocol (MCP).
> L239: Once connected, the MCP server provides these tools to your agent:

## 星数曲线

```mermaid
xychart-beta
    title "elastic/mcp-server-elasticsearch 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 734 --> 753
    line [735, 736, 737, 739, 740, 741, 742, 744, 746, 748, 750, 751, 752, 752]
```

2026-11-22 735 → 2026-12-21 752（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `245a76daf632` · [字段定义](../../DATASET.md)*
