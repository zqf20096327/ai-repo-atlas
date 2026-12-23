# robustmq/robustmq

⭐ 1,883 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/robustmq/robustmq) · [官网](http://robustmq.com/) · 组织维护 · 中文 README

**面向 AI 时代的统一消息引擎，含多 Agent 通信协议 mq9**

Rust 编写的统一消息引擎，单二进制、无外部依赖，原生支持 MQTT/Kafka/NATS/AMQP/mq9 五种协议，共享同一存储层，一条消息可被任意协议消费。mq9 为第五个原生协议，面向多 Agent 系统：提供 AgentCard 数据模型、关键词能力发现、每 Agent 持久邮箱（3 级优先级、FETCH+ACK 拉取）、N-to-N 拓扑，经 mq9.a2a SDK 封装支持 A2A 协议，并兼容 MCP/ANP。当前处于早期开发阶段，仅 MQTT core 可用，Kafka/NATS/AMQP/mq9 在开发中，生产可用目标为 0.4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种协议共享一个存储层：一次写入、任意协议消费
- mq9 协议提供 Agent 注册发现与持久邮箱（3 级优先级、FETCH+ACK）
- mq9.a2a SDK 门面封装官方 a2a-sdk，兼容 MCP 与 ANP
- 单二进制零依赖，内置 Raft 共识，支持边缘到云端部署

## 适用场景

- 为多 Agent 系统提供注册发现与异步可靠通信
- 物联网边缘设备通过 MQTT 发布、Kafka 侧消费的管道
- 企业从 RabbitMQ 迁移 AMQP 消息
- 需要单二进制零依赖部署的边缘消息网关

## 场景标签

 · 领域:基础设施/消息中间件

## 证据(README 行号)

> L31: RobustMQ is a unified messaging engine built with Rust. One binary, one broker, no external dependencies — deployab
> L54: **mq9** is the infrastructure layer for multi-agent systems, built as RobustMQ's fifth native protocol. It solves t
> L77: - 🤖 **mq9 — Multi-Agent infrastructure**: Agent registry with keyword search, per-Agent persistent mailbox, 3-tier 

## 星数曲线

```mermaid
xychart-beta
    title "robustmq/robustmq 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1864 --> 1884
    line [1865, 1867, 1869, 1868, 1870, 1871, 1872, 1874, 1875, 1877, 1878, 1879, 1882, 1883, 1883]
```

2026-11-24 1,865 → 2026-12-23 1,883（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5c19a8ed11da` · [字段定义](../../DATASET.md)*
