# noxred-research/proxyx

⭐ 4 · Rust · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/noxred-research/proxyx) · [官网](https://proxyx.dev) · 组织维护

**面向授权安全研究的 AI/LLM 原生代理网关与流量捕获平台**

用 Rust 编写的开源代理平台，一个 workspace 构建两个二进制：一是池网关，通过 HTTP CONNECT/SOCKS5 入口从住宅、ISP、数据中心、移动 IP 池租用出口并转发流量；二是带 TLS 拦截的会话代理，按会话捕获 HTTP/WebSocket 交换；另有 REST/GraphQL 控制平面，将捕获写入 ClickHouse 或 OpenSearch/Elasticsearch。AI 部分包括 MCP 服务器（供 AI agent 查询健康、搜索捕获流量、经审批管理会话与策略）及可选的被动捕获分析与 LLM 工具。仅发布源码，需自建或用 Dockerfile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 池网关：HTTP CONNECT/SOCKS5 入口，用户名语法选择出口类型、国家、粘性会话与轮换
- 会话代理：TLS 拦截、header 注入、捕获经 Redis Streams/Kafka/RabbitMQ 管道写入 ClickHouse 或 OpenSearch/Elasticsearch
- MCP 服务器（stdio 与 streamable HTTP）让 AI agent 监控与经审批变更会话、策略
- 可选被动捕获分析：认证流、敏感数据发现、自然语言流量查询，默认关闭

## 适用场景

- 对自有或获授权的代理基础设施做池化出口 IP 管理与轮换
- 在授权测试中按会话拦截并记录 HTTP/WebSocket 流量
- 通过 MCP 让 AI agent 查询代理健康状态并搜索已捕获流量

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L46: |**AI/LLM-native**|An MCP server (`proxyx mcp`, stdio and streamable HTTP) lets AI agents monitor health, capacity,
> L20: ProxyX is one Rust workspace that builds two binaries and covers three jobs that usually need three separate produc

## 星数曲线

```mermaid
xychart-beta
    title "noxred-research/proxyx 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `be02b41f8278` · [字段定义](../../DATASET.md)*
