# Jwuthri/Tracely-ai

⭐ 1,116 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Jwuthri/Tracely-ai) · [官网](https://tracely-ai.com) · 个人维护

**给 AI Agent 做 trace 级 CI/CD 的自托管可观测与回归平台**

Tracely 以 OTLP 接收 agent trace，将 agent 语义（conversation/turn/step）建为索引列；内置结构检查与 LLM-as-judge 评估器对每条运行打分，失败自动聚簇为 issue；失败 trace 可一键固化为带录制工具/LLM fixture 的回归用例，在 CI 中离线重放（tracely gate 阻断 PR），并支持 Slack/邮件/webhook 告警流。整体栈含 API、worker、UI、Postgres、ClickHouse、Redis、MinIO，可 Docker 一键自托管或部署到 Railway/Coolify/EKS。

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

- 失败 trace 固化为 hermetic 回归用例并附 fail-to-pass 契约
- CI 重放基于录制 fixture，离线、无 API key 与模型开销
- LLM judge 覆盖 conversation/run/span 三级并提供人工校准界面
- API 兼作 MCP 端点，供编码 agent 驱动工作区

## 适用场景

- 上线后把生产环境的 agent 失败转成 CI 回归测试
- 按失败聚簇分诊 agent 的坏运行并追踪发生率
- 在合并前阻断会复现已修复故障的 PR
- 对多 agent 系统做对话回放与团队共享审查

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Trace-native CI/CD for AI agents.** Tracely grades every agent trace as it lands, clusters the
> L97: The suite replays in CI against recorded fixtures: deterministic, offline, **no API keys and no model
> L126: |**Ingest**|OTLP/HTTP from any language; blob-first durability (S3 before the queue); agent semantics as indexed c

## 星数曲线

```mermaid
xychart-beta
    title "Jwuthri/Tracely-ai 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 1098 --> 1317
    line [1299, 1132, 1122, 1120, 1119, 1120, 1117, 1116, 1117, 1118, 1119, 1120, 1118, 1117, 1119, 1118, 1116, 1116]
```

2026-11-19 1,299 → 2026-12-18 1,116（-183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ecf37722a255` · [字段定义](../../DATASET.md)*
