# groundlens-dev/groundlens

⭐ 158 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**确定性校验引擎：核验 AI 回答的数字、日期与字段并留存签名证据**

以 Rust 引擎实现的确定性校验层：将 LLM 回答中的数值计算、日期与结构化字段与可信来源比对，输出 PASS/REVIEW/FAIL 三态判定，并对每条记录签名、按链式哈希存储（JSONL/S3 Object Lock/Azure Blob）。基础包本地运行，无需模型、API key 或额外依赖；可与 LLM-as-judge 策略共存（FAIL 时阻止调用 judge），支持 Langfuse、OpenTelemetry/Grafana、MCP（Claude Code/Codex/Cursor/VS Code）及 OpenClaw 技能集成。字段语法仅覆盖部分英文与西班牙文表述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性精确检查优先，无需第二个 LLM 作为 judge
- 签名记录链式存储：JSONL、S3 Object Lock、Azure Blob 三种 sink
- 四类公共数据集基准（SEC/Jira/NYC 311/FinQA），中位延迟 0.1–0.26 ms
- MCP 服务器提供 5 个只读工具，支持主流编码客户端接入

## 适用场景

- AI 助手输出财务数字前先核验是否与台账一致
- 满足 EU AI Act 等治理要求时留存签名审计证据
- 已有 LLM-as-judge 流程中用精确检查先行过滤，降低 judge 调用
- 在 Langfuse/Grafana 中监控回答的 FAIL 率并配置告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L20:  Deterministic
> L191: - **Metrics:** `groundlens_decisions_total{decision, policy}`, `groundlens_reasons_total{reason, decision, policy}

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 23 --> 170
    line [35, 57, 75, 95, 126, 158]
```

2026-12-16 35 → 2026-12-22 158（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `17165e5affc7` · [字段定义](../../DATASET.md)*
