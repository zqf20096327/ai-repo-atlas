# groundlens-dev/groundlens

⭐ 260 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 个人维护

**AI 回答的确定性核验引擎：对照源记录校验数字与字段并留签存证**

Rust 引擎实现的确定性核验层：将 AI 回答中的数字、计算、日期与结构化字段对照可信源记录校验，输出 PASS/REVIEW/FAIL 三级判定并生成带签名的证据记录供审计与治理使用，不依赖第二个 LLM。可与 LLM-as-judge 策略叠加，精确校验先行、FAIL 时跳过 judge 调用。以 Python 包发布，本地运行无需模型或 API key；集成 Langfuse、OpenTelemetry/Grafana，并通过 MCP 与 OpenClaw 技能暴露核验工具。基准部分注明结果仅描述受控测试用例。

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

- 确定性校验：精确检查先行，PASS/REVIEW/FAIL 附签名记录
- 无需第二个 LLM 与 API key，基础包本地运行
- 支持 LLM-as-judge 策略叠加，FAIL 时阻断 judge 调用
- 集成 Langfuse、OpenTelemetry/Grafana、MCP 与 OpenClaw

## 适用场景

- 上线前核验 AI 回答中的数字、日期与字段是否与源记录一致
- 为合规治理留存带签名的核验证据记录
- 为现有 LLM-as-judge 流程减少送审 judge 的答案量
- 通过 Grafana/Prometheus 监控回答失败率并设置告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L24:  Keep it. With a judge-enabled policy, GroundLens runs the exact checks first. A FAIL stops the call to the judge. 
> L63: python -m pip install --upgrade groundlens

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 13 --> 282
    line [35, 57, 75, 95, 126, 158, 186, 216, 247, 259, 260]
```

2026-12-16 35 → 2026-12-30 260（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `4ee6b86d57b1` · [字段定义](../../DATASET.md)*
