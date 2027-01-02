# groundlens-dev/groundlens

⭐ 260 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**确定性校验引擎：核验 AI 回答中的数字与字段是否与来源一致**

面向已运行 LLM 应用的团队，对回答中的数字、计算、日期与结构化字段执行确定性检查，输出 PASS/REVIEW/FAIL 并保留带签名的记录用于 AI 治理与审计。Rust 引擎本地运行，无需第二模型或 API key；支持自定义策略、批量核验（1–32 条）、带证据的日志存储，并提供 Langfuse、Grafana/OpenTelemetry、MCP、OpenClaw 等集成。限制：字段语法仅覆盖部分英文与西班牙语表达，需解释性判断的声明需交给评审或 judge。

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

- 确定性检查：不调用第二个 LLM，FAIL 时跳过 judge 调用
- 输出 PASS/REVIEW/FAIL 并生成带签名的证据记录
- 提供 SEC、Public Jira、NYC 311、FinQA、RAGTruth 上的基准测试数据
- 集成 Langfuse、Grafana/OpenTelemetry、MCP 服务器与 OpenClaw 技能

## 适用场景

- 核验 RAG 或 Agent 回答中的数字与字段是否与来源记录一致
- 为 EU AI Act 合规保留带签名的审计日志
- 接入 Langfuse/Grafana 监控失败率并设置告警
- 通过 MCP 在 Claude Code、Cursor、VS Code 中调用核验工具

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # Deterministic Verification Engine
> L16:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L22:  Keep it. With a judge-enabled policy, GroundLens runs the exact checks first. A FAIL stops the call to the judge. 
> L166: ## Integrations

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 282
    line [35, 57, 75, 95, 126, 158, 186, 216, 247, 259, 260, 260]
```

2026-12-16 35 → 2027-01-02 260（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2898fe5280ab` · [字段定义](../../DATASET.md)*
