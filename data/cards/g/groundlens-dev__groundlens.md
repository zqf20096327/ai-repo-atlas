# groundlens-dev/groundlens

⭐ 126 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**面向 LLM 回答的确定性校验引擎，留签名审计记录**

以确定性精确检查核对 LLM 回答中的数字、计算、日期与结构化字段，不依赖第二个 LLM，输出 PASS/REVIEW/FAIL 决策与哈希链式签名的记录，支持存入 JSONL/S3 Object Lock/Azure Blob/Postgres。提供 Langfuse、OpenTelemetry/Grafana、MCP 与 OpenClaw 技能集成，可外接 openai 兼容、Azure OpenAI、Bedrock 客户端作 judge（judge 只能升级为 REVIEW/FAIL）。字段语法仅覆盖部分英文与西班牙语表达。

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

- 精确检查先行，PASS/REVIEW/FAIL 决策附签名记录
- 记录以哈希链存入 JSONL/S3 Object Lock/Azure Blob/Postgres
- 集成 Langfuse、OpenTelemetry/Grafana 指标、告警与仪表盘
- 通过 MCP 暴露五个只读工具，适配 Claude Code/Codex/Cursor 等

## 适用场景

- 在 AI 助手发送含数字的回答前校验其与源记录一致
- 按 EU AI Act 高风险策略留存可验证的审计证据
- 用 Grafana 监控回答通过率并对失败率告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L245: The exact checks can flag incorrect figures, arithmetic errors, mismatched entities and unexpected units. They can
> L254: |Adapter|Client|

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 26 --> 135
    line [35, 57, 75, 95, 126]
```

2026-12-16 35 → 2026-12-21 126（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5eeedada8116` · [字段定义](../../DATASET.md)*
