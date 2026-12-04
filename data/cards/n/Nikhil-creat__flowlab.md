# Nikhil-creat/flowlab

⭐ 4 · HTML · 推送 2026-10-29 · [GitHub](https://github.com/Nikhil-creat/flowlab) · 个人维护

**AI 原生工作流引擎：持久执行、自愈代理与 CNN 检查**

基于 PostgreSQL、Kafka 和 Redis 的事件溯源持久执行工作流引擎。核心机制包括写前事件日志、崩溃后重放、幂等键、带退避的重试、熔断器与死信队列。内置 Planner/Exec/Critic 代理，破坏性操作需人工批准；提供 ONNX 格式的 CNN 图像检查与基于 pgvector 的 RAG 上下文获取活动；安全层面支持 OIDC + RBAC、TLS 1.3 与字段级加密。运行需配置 PG_PASSWORD、FIELD_KEY_HEX 与 GROQ_API_KEY，并提供 MobileNet ONNX 模型文件，通过 docker compose 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件溯源持久执行：写前日志、崩溃重放、幂等键
- Planner/Exec/Critic 代理与破坏性操作人工批准
- ONNX CNN 图像检查与 pgvector RAG 上下文活动
- OIDC + RBAC、TLS 1.3、AES-256-GCM 字段加密

## 适用场景

- 需要崩溃恢复与重放的长时间运行工作流编排
- 工作流中嵌入图像检查与 RAG 上下文获取步骤
- 需要人工审批敏感操作的代理化流程自动化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AI-native, crash-proof workflow engine.** Event-sourced durable execution on PostgreSQL, Kafka and Redis, with age
> L10: - Planner / Exec / Critic agents with human approval for destructive actions
> L11: - `CNN_IMAGE_INSPECTION` (ONNX) and `RAG_CONTEXT_FETCH` (pgvector) activities

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/flowlab 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `a220554f33c9` · [字段定义](../../DATASET.md)*
