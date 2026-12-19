# groundlens-dev/groundlens

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**确定性校验引擎：核对 AI 答案中的数字与字段并留存签名证据**

以 Rust 引擎实现的确定性核验库：将 AI 答案中的数字、日期与结构化字段与源记录比对，输出 PASS/REVIEW/FAIL 三态判定，并为每次判定生成哈希链式签名记录，可写入 JSONL、S3 Object Lock、Azure Blob 或 Postgres。本地运行，不调模型、不联网、无需 API key。可接 LLM-as-a-judge 作为补充（judge 只能升级不能放行），并提供 Langfuse、OpenTelemetry/Grafana 观测集成与 MCP server、OpenClaw skill 等接入方式。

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

- 确定性精确检查优先，判定结果带签名记录，每次写入形成哈希链
- 本地运行：无账号、无 API key、无模型、无网络，延迟 10.6 ms、零 token
- 集成 Langfuse、OpenTelemetry/Grafana 指标与告警
- MCP server（verify_answer/verify_run/verify_records）供 Claude Code、Cursor、VS Code 等 MCP 客户端调用

## 适用场景

- 上线前核验 LLM 回答中的数字与字段是否与源文档一致
- 按策略留存可签名的审计证据以支撑 AI 治理与合规
- 在 LLM-as-a-judge 之前先拦截可精确判伪的回答
- 通过 Grafana 监控回答失败率并设置告警

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # Deterministic Verification Engine
> L86: Runs locally: no account, no API key, no model, no network. The signed record is in `records/` before `check` retur
> L232: The exact checks catch a figure that is wrong, miscalculated, from another company or of another kind than asked. 

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 79
    line [35, 57, 75]
```

2026-12-16 35 → 2026-12-19 75（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fc5a0f95d9d5` · [字段定义](../../DATASET.md)*
