# langfuse/langfuse-python

⭐ 531 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langfuse/langfuse-python) · [官网](https://langfuse.com/docs/observability/sdk/overview) · 组织维护

**Langfuse 平台的 Python SDK：接入 LLM 可观测与评测**

面向将应用接入 Langfuse 平台（云或自托管）的开发者：基于 OpenTelemetry 做 observability/tracing，覆盖数据集与实验（提示/模型变更的离线评估与回归测试，支持 GitHub Actions CI）、LLM-as-a-judge 与自定义评分、提示管理及完整 REST API 客户端。v5 为当前主版本，要求 Python 3.11+ 且服务端为 Langfuse Cloud 或自托管 4.59.0+；旧 v2 客户端 API 已弃用。除实时 ingestion 外，多数 GET API 可有最长 10 分钟延迟。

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

- 基于 OpenTelemetry 的 tracing，含 OpenAI 与 LangChain 集成
- 数据集与实验：离线评估与回归测试，支持 CI 接入
- LLM-as-a-judge 与自定义评分、提示管理、REST API 客户端
- AI Gateway：托管 provider 密钥、预算与限流并记录调用 trace

## 适用场景

- 为我的 LLM 应用接入 tracing 与评估的 Python 侧 SDK
- 在 CI 中对提示/模型改动做回归测试
- 通过网关统一管理 provider 密钥与预算并留痕调用

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # Langfuse Python SDK
> L23: The Langfuse Python SDK covers the full platform: **observability/tracing** (OpenTelemetry-based, with OpenAI and L

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-python 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 515 --> 532
    line [516, 517, 519, 520, 522, 524, 525, 526, 527, 529, 528, 530, 529, 530, 531, 531]
```

2026-11-24 516 → 2026-12-23 531（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0ece2a99467a` · [字段定义](../../DATASET.md)*
