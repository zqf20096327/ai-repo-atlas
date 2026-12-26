# Jwuthri/Tracely-ai

⭐ 1,116 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Jwuthri/Tracely-ai) · [官网](https://tracely-ai.com) · 个人维护

**为 AI agent 提供 trace 采集、评测与 CI 回归门禁的平台**

自托管的开源平台，提供 agent 追踪、评测与 CI 集成：通过 Python SDK 或 OTLP/HTTP 接入 agent，采集对话 trace；将失败聚类并固化为回归测试用例，在 CI 中以录制回放或在线模拟方式重放，非零退出阻断 PR 合并。内置缺失工具与执行错误检查（无需模型 key），judge/对抗场景/审计需配置 OpenRouter。技术栈含 FastAPI、Redis、Celery、Postgres、ClickHouse、S3/MinIO，支持 Docker Compose、Railway、Kubernetes 等部署方式，提供 MCP server 与 Slack 告警。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 失败 trace 聚类并提升为回归测试用例，CI 中阻断 PR
- 录制回放（hermetic replay）与在线 replay 两种门禁方式
- Python SDK 自动 instrumentation，其他语言走 OTLP/HTTP
- 本地 MCP server 供编码 agent 查询 trace 并建议回归测试

## 适用场景

- 在 CI 中为 agent 行为加回归门禁，防止生产故障复发
- 调查客户反馈：按对话筛选、查看重试与失败步骤时间线
- 用 judge 与对抗场景在发布前检验 agent 回答质量
- 跟踪失败率、延迟、token 成本的趋势变化

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Open-source tracing, evaluation and CI for AI agents. Self-host with Docker Compose.
> L130: Choose the check that matches how you run your agent. The CLI reads

## 星数曲线

```mermaid
xychart-beta
    title "Jwuthri/Tracely-ai 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1115 --> 1121
    line [1120, 1119, 1120, 1117, 1116, 1117, 1118, 1119, 1120, 1118, 1117, 1119, 1118, 1116, 1117, 1116, 1117, 1116]
```

2026-11-27 1,120 → 2026-12-26 1,116（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d324da000d11` · [字段定义](../../DATASET.md)*
