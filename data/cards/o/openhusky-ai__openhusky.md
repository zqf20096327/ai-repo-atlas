# openhusky-ai/openhusky

⭐ 4 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/openhusky-ai/openhusky) · [官网](https://openhusky.dev) · 组织维护 · 中文 README

**Java 高并发应用的嵌入式 Agent 运行时框架**

面向 Java 17+ 的 Agent Harness 与可嵌入运行时，定位弥合 LLM 演示与高并发 ToC 应用、严格 ToB 系统之间的工程落差。核心机制包括：零框架微内核（15 套 ArchUnit 约束）、并行工具执行与免往返展示工具、纯 JDBC 多 Pod 无状态集群与 Fencing 租约、零密钥跨 Pod 挂起式人工审批（HITL）、事件溯源树会话、三种多 Agent 编排模式，以及 AG-UI/A2A/MCP 双向协议栈与离线回放评测闭环。模块经 Maven Central 分发，附 Spring Boot starter。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零框架微内核 + 独立可消费模块，经 15 套 ArchUnit 套件强制约束
- 并行/流中工具执行与 endsTurnOnSuccess() 免额外 LLM 往返的展示工具
- 纯 JDBC 多 Pod 集群，Fencing 租约防脑裂，零中间件部署于 Kubernetes
- AG-UI v1.0、A2A、双向 MCP 2025-11-25 原生协议覆盖

## 适用场景

- 为电商购物助手/商家副驾构建高并发 Agent 后端
- 在企业既有 Spring Boot 服务中嵌入多 Agent 工作流自动化
- 搭建带人工审批与租户配额的多租户客服工单系统
- 构建带会话检查与离线评测的 coding agent 工作台

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The Production-Grade Agent Harness &amp; Embeddable Agent Runtime for Java.
> L19: **OpenHusky** is an independently engineered **Agent Harness & embeddable Agent Runtime for Java** built to bridge 
> L25:  - OpenHusky isolates the runtime into a zero-framework **Java 17+** microkernel (auto-enabling native **JDK 21+ Vi

## 星数曲线

```mermaid
xychart-beta
    title "openhusky-ai/openhusky 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `2297e00252ce` · [字段定义](../../DATASET.md)*
