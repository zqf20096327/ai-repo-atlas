# KafClaw/KafClaw

⭐ 21 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/KafClaw/KafClaw) · [官网](https://kafclaw.scalytics.io) · 组织维护

**基于 Kafka 的 Go 多智能体协作框架**

以 Go 编写的智能体协调框架，通过 Kafka 主题层级连接自治 AI 智能体，提供群组协作、层级编排、共享内存（S3/LFS 支持）与分布式技能路由。消息采用类型化信封（announce/request/response/trace/memory/audit）与 JSON 线格式，任意能收发 Kafka 消息的进程均可作为智能体（Go/Python/Node/Rust/shell 或 WhatsApp/Telegram 桥接）。支持 standalone/group/full/headless 四种运行模式，内置工具注册表、策略引擎、调度器与 SQLite 时间线库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化 Kafka 主题信封协议，带关联 ID 与时间戳的可观测消息流
- 智能体异构性：任何 Kafka 客户端进程均可接入，线格式为 JSON
- 层级编排支持父子委托链与 public/shared/private 安全分区
- 共享内存与向量索引（SQLite-vec/Qdrant）支持跨智能体 RAG 检索

## 适用场景

- 让多语言异构智能体通过 Kafka 完成任务委托与协作
- 以分层编排和安全分区管理大规模智能体部署
- 在无单一 LLM 供应商锁定的前提下运行分布式智能体集群

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L38: KafClaw is an agent coordination framework built in Go. It connects autonomous AI agents through Kafka-based messag
> L113: - **Agent loop** with LLM provider abstraction (OpenAI, OpenRouter)

## 星数曲线

```mermaid
xychart-beta
    title "KafClaw/KafClaw 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ff3488e8b64` · [字段定义](../../DATASET.md)*
