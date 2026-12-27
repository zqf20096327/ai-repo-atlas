# Jwuthri/Tracely-ai

⭐ 1,116 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Jwuthri/Tracely-ai) · [官网](https://tracely-ai.com) · 个人维护

**AI agent 的追踪、评测与 CI 回归门禁平台**

Tracely 是面向 AI agent 的开源自托管平台：通过 OTLP/SDK 采集 agent 运行 trace，在时间线中检查多轮、多 agent 的每步调用；将生产失败固化为密封回归用例（记录模型与工具响应后可离线重放），在 CI 中通过 replay/simulate/gate 三种检查阻塞 PR 合并。内置基于规则的缺失工具与错误检查（无需模型 key），LLM judge、对抗场景与审计需配置 OpenRouter。支持 Docker Compose 部署、GitHub Actions 工作流、Slack 告警与本地 MCP 服务器，提供 Python SDK 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生产失败捕获并固化为回归用例，CI 中重放阻塞 PR
- 三种门禁方式：密封重放、多轮场景模拟、trace 评分
- 内置无模型 key 的规则检查；judge/审计可配 OpenRouter
- 自托管架构：FastAPI + ClickHouse/Postgres + Celery/Redis + Next.js

## 适用场景

- 在 PR 合并前拦截 agent 行为回归
- 排查客户反馈对应的 agent 失败 trace
- 对比失败与通过运行，定位性能变化原因
- 通过 MCP 在编辑器中查询失败并生成回归测试建议

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Open-source tracing, evaluation and CI for AI agents. Self-host with Docker Compose.
> L20: Tracely captures both calls, checks the run for errors and lets you turn a failure into a test for the next pull re
> L133: Choose the check that matches how you run your agent. The CLI reads

## 星数曲线

```mermaid
xychart-beta
    title "Jwuthri/Tracely-ai 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1115 --> 1121
    line [1119, 1120, 1117, 1116, 1117, 1118, 1119, 1120, 1118, 1117, 1119, 1118, 1116, 1117, 1116, 1117, 1116, 1116]
```

2026-11-28 1,119 → 2026-12-27 1,116（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `00d4ac021fc3` · [字段定义](../../DATASET.md)*
