# groundlens-dev/groundlens

⭐ 260 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**对 AI 回答的数字、日期与字段做确定性核验并留存签名证据的引擎**

以 Rust 实现的确定性核验引擎：将回答中的数字、计算、日期与结构化字段与来源记录比对，输出 PASS/REVIEW/FAIL 及带签名的证据记录，全程不调用第二个 LLM。可配置策略（policy）以映射字段、绑定公式与舍入规则；与 Langfuse、OpenTelemetry/Grafana、MCP 及 OpenClaw 集成，可通过 MCP 或技能在 Claude Code、Cursor 等客户端中调用。基准含 SEC、Jira、NYC 311、FinQA、RAGTruth 数据集，作者自注结果仅描述受控测试用例。字段语法仅覆盖部分英文与西班牙文表达，超出范围的表述路由至人工或 judge。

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

- 确定性检查优先，无需第二 LLM 或 API key
- PASS/REVIEW/FAIL 判定附带签名证据记录，可经 JSONL sink 落盘
- 提供 Langfuse 观测、OpenTelemetry 指标与 Grafana 面板/告警集成
- 通过 MCP 暴露五个只读工具，兼容 Claude Code、Codex、Cursor、VS Code 等客户端

## 适用场景

- 在助手发送含数字的回答前核验其与来源文档一致
- 为 LLM 回答的合规审查留存带签名的判定证据
- 在 Langfuse 或 Grafana 中监控回答失败率并设置告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L24:  Keep it. With a judge-enabled policy, GroundLens runs the exact checks first. A FAIL stops the call to the judge. 
> L237: GroundLens 7.1.0 exposes five read-only tools over stdio. Check one draft with `verify_answer` or up to 32 with `v

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 282
    line [35, 57, 75, 95, 126, 158, 186, 216, 247, 259, 260, 260]
```

2026-12-16 35 → 2027-01-01 260（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `20af7c3d0f70` · [字段定义](../../DATASET.md)*
