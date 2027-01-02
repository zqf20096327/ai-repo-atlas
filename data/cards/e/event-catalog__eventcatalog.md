# event-catalog/eventcatalog

⭐ 3,045 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/event-catalog/eventcatalog) · [官网](https://eventcatalog.dev) · 组织维护

**为工程团队与 AI agent 编目软件架构的文档工具**

EventCatalog 是软件架构文档工具：以文件形式记录领域、系统、服务、消息与 schema，生成展示各部分关联关系的网站，文档随代码存放在用户自己的仓库并自行托管。功能包括架构图、服务消息流向图、可搜索的 schema 浏览器（OpenAPI/AsyncAPI/Protobuf 等）、业务流程视图、语义化版本，以及 AI 聊天和 MCP server 供以自然语言询问架构。提供 15+ 个从 AsyncAPI、OpenAPI、Kafka 等生成文档的生成器；支持 OAuth2、RBAC 等组织功能。Node.js 运行，通过 npx 脚手架创建。BSL 1.1 许可，对营收/融资低于 1000 万美元的组织免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天与 MCP server，支持自然语言询问架构并供 AI 工具读取目录
- schema 浏览器覆盖 OpenAPI、AsyncAPI、Protobuf、JSON Schema、Avro 等并可按字段搜索
- 15+ 生成器从 AsyncAPI、OpenAPI、Kafka、Confluent、AWS EventBridge 生成文档
- 语义化版本、OAuth2、RBAC、schema 治理与破坏性变更检测

## 适用场景

- 为微服务与事件驱动架构建立统一文档站点
- 让团队成员搜索和查看各服务的 schema 与消息流向
- 通过 MCP server 让 AI 工具读取架构目录回答问题
- 用流程视图向读者展示业务流程的每一步

## 场景标签

 · 领域:开发者工具/架构文档

## 证据(README 行号)

> L17: EventCatalog is a documentation tool for software architecture.
> L25: - **Ask a question.** The AI chat and the MCP server answer questions about your architecture.
> L83: - **AI chat and MCP server.** Ask questions about your architecture in usual language. Your AI tools can read the c

## 星数曲线

```mermaid
xychart-beta
    title "event-catalog/eventcatalog 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2979 --> 3047
    line [2984, 2985, 2989, 2994, 2998, 3005, 3008, 3012, 3014, 3017, 3021, 3023, 3024, 3026, 3027, 3030, 3033, 3034, 3035, 3037, 3038, 3039, 3040, 3042, 3042]
```

2026-12-04 2,984 → 2027-01-02 3,042（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4bd1f2a464a0` · [字段定义](../../DATASET.md)*
