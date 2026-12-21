# tomtom215/a2a-rust

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/tomtom215/a2a-rust) · [官网](https://a2a-rust.com/) · 个人维护

**构建互操作 AI agent 的 Rust A2A 协议 SDK**

面向 Agent2Agent (A2A) v1.0.1 规范的独立 Rust SDK 实现，不依赖 OpenSSL，为客户端与服务端提供 JSON-RPC 2.0、REST、WebSocket、gRPC 四种传输绑定。服务端框架包含可插拔存储（内存/SQLite/PostgreSQL）、多租户隔离、限流配额、优雅停机与 TLS；客户端提供多 agent 委派编排、负载均衡、重试与幂等键；另含 OpenTelemetry/Langfuse 可观测性、Grafana 仪表盘与 JWS agent 卡片签名。作者声明这是非官方实现，与官方 a2aproject/a2a-rs 互操作并在仓库内保存符合性证据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种传输绑定（JSON-RPC/REST/WebSocket/gRPC），client 与 server 双侧
- 多 agent 编排：DelegationGroup、LeaseGroup、预算切分与监督者恢复
- 多租户 fail-closed 隔离与限流、配额、幂等键扩展
- OpenTelemetry/Langfuse 内置遥测与三份 Grafana 仪表盘

## 适用场景

- 用 Rust 构建符合 A2A 规范的 agent 服务端与客户端
- 跨副本的多 agent 委派编排与任务取消/续租管理
- 需要多租户、限流与审计遥测的 agent 平台后端
- 本地模型驱动的工具循环 agent 与协议符合性测试

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: A Rust implementation (no OpenSSL) of the **Agent2Agent (A2A) protocol**, written against the **v1.0.1** wire speci
> L23: Build, connect, and orchestrate AI agents with a type-safe, async-first SDK spanning four transports — JSON-RPC 2.0
> L31: **Which Rust SDK?** If you want the A2A project's own implementation, use `a2aproject/a2a-rs`: it is the official S

## 星数曲线

```mermaid
xychart-beta
    title "tomtom215/a2a-rust 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `68bf90c21a14` · [字段定义](../../DATASET.md)*
