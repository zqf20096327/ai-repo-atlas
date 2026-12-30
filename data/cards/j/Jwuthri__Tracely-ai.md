# Jwuthri/Tracely-ai

⭐ 1,117 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Jwuthri/Tracely-ai) · [官网](https://tracely-ai.com) · 个人维护

**AI agent 追踪与评测 CI 工具：把生产失败固化为回归测试**

面向 AI agent 的可自托管追踪、评测与 CI 平台：采集 agent 调用轨迹，自动聚类问题，将失败固化为密封回归用例，在 CI 中以录制回放方式重跑并阻断 PR。后端为 FastAPI，存储链路含 S3/MinIO、Redis、Celery、Postgres 与 ClickHouse，前端为 Next.js；提供 Python SDK（pip 包 tracely-ai）、OTLP/HTTP 接入、CLI 门禁命令、GitHub Actions workflow、Slack 告警及本地 MCP 服务器。基于模型的 judge/对抗场景需配置 OpenRouter；缺工具与执行错误检查无需模型 key。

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

- 生产失败自动固化为回归用例并在 PR 门禁中回放
- 录制回放无需模型 key，严格模式报告 INCOMPLETE
- replay/simulate/gate 三种门禁命令与 GitHub Actions 集成
- 本地 MCP 服务器与 12 个工作区工作流（MCP prompts）

## 适用场景

- 上线后持续收集 agent 生产失败并转入回归测试
- 在 PR 阶段阻断 agent 行为退化（缺工具调用、执行报错）
- 排查客户报告：按 trace 过滤输入、重试与多 agent 交接
- 配置 judge、对抗场景与发布前审计

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Open-source tracing, evaluation and CI for AI agents. Self-host with Docker Compose.
> L133: Choose the check that matches how you run your agent. The CLI reads

## 星数曲线

```mermaid
xychart-beta
    title "Jwuthri/Tracely-ai 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 1115 --> 1121
    line [1117, 1116, 1117, 1118, 1119, 1120, 1118, 1117, 1119, 1118, 1116, 1117, 1116, 1117, 1116, 1117]
```

2026-12-01 1,117 → 2026-12-30 1,117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1f32168aa1c8` · [字段定义](../../DATASET.md)*
