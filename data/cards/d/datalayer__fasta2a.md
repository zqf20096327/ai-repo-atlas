# datalayer/fasta2a

⭐ 231 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/datalayer/fasta2a) · [官网](https://pypi.org/project/fasta2a) · 组织维护

**把任意 AI Agent 转为 A2A 协议服务器的 Python 库**

Python 实现的 A2A 协议库，与具体 agentic 框架无关：开发者通过提供 Storage（存储任务与对话上下文）、Broker（调度任务）、Worker（执行任务）三个组件接入，可将任意框架的 agent 暴露为兼容 ASGI 的服务器，也可通过 gRPC 提供服务。内置 InMemoryStorage/InMemoryBroker 起步实现，Worker 可独立于 web 服务器部署在另一台机器或进程。支持 SSE 流式发布状态与产物、协议扩展协商、输入/输出媒体类型声明。MIT 许可，核心依赖为 starlette、pydantic、opentelemetry-api。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 框架无关：任何 agentic 框架均可实现 Worker 组件接入
- message/stream 以 SSE 流式发布状态变更与产物（可分块）
- 支持协议扩展的 URI 协商与 required 扩展强制校验
- 可经 gRPC 提供服务（Python 3.10+，需自行配置 TLS/认证）

## 适用场景

- 将已有 pydantic_ai.Agent 暴露为 A2A 兼容服务器
- 为自研 agent 框架接入 A2A 协议生态
- 以独立进程/机器部署 Worker 执行 agent 任务

## 场景标签

 · 领域:AI 基础设施/agent 协议

## 证据(README 行号)

> L9: **FastA2A** is an agentic framework agnostic implementation of the A2A protocol in Python.
> L30: To use **FastA2A**, you need to bring the `Storage`, `Broker` and `Worker` components.
> L166: **FastA2A** is built on top of Starlette, which means it's fully compatible

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/fasta2a 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-31"]
    y-axis "stars" 226 --> 232
    line [227, 228, 229, 230, 231, 231]
```

2026-12-02 227 → 2026-12-31 231（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8e5ce4df155e` · [字段定义](../../DATASET.md)*
