# aijacob/agentpulse

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/aijacob/agentpulse) · [官网](https://www.athuliyjujacob.com) · 个人维护

**自托管的 AI agent 与 LLM 应用可观测性平台：追踪调用、令牌与成本**

以单容器加 PostgreSQL 部署的开源可观测性平台，面向自托管运行 AI agent 与 LLM 应用的团队。每次执行记录为分层 trace（agent/LLM/工具/检索/HTTP span，含输入输出、令牌、成本、延迟、错误），并提供总览仪表盘、成本预算与告警、按类型分组归类的错误、SSE 实时活动流；服务端存储前做脱敏，支持保留策略、导出与删除。提供 TypeScript 与 Python SDK，遵循 OpenTelemetry GenAI 语义约定。当前为 v0.1 alpha，SDK 尚未发布到 npm/PyPI，需从本仓库构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次执行记录为分层 waterfall trace，含令牌、成本、延迟与错误
- 成本预算告警、错误分组归类（限流/超时/无效响应等）、SSE 实时活动流
- 服务端存储前脱敏、可配置保留/导出/删除，Argon2id 账户与 RBAC
- 单容器 + PostgreSQL 架构，无 Redis、消息队列或第三方服务

## 适用场景

- 排查 agent 运行失败发生在哪一步
- 按 agent、模型或客户追踪 LLM 账单与预算
- 监控模型调用 p95 延迟与限流命中频率
- 在不外发提示词的前提下自托管收集 trace 数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Open-source observability for AI agents and LLM apps
> L32: AgentPulse records each execution as a **trace**: a tree of agent, LLM, tool, retrieval and HTTP spans with inputs,
> L47: |🔍 **Agent tracing**|Every run as a hierarchical timeline (waterfall) of agent, LLM, tool, function, retrieval and 

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/agentpulse 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-12 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `98fae5bd58d2` · [字段定义](../../DATASET.md)*
