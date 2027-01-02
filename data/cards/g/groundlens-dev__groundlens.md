# groundlens-dev/groundlens

⭐ 260 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**对 LLM 回答做确定性核验的引擎：比对来源并留存签名证据**

以 Rust 为核心引擎、Python 包形式分发的确定性核验工具：对照来源记录核对数字、计算、日期与结构化字段，输出 PASS/REVIEW/FAIL 判定并生成带签名的证据记录。与 LLM-as-judge 配合时先跑精确检查，FAIL 可拦截送判调用。支持通过 sink 存储签名记录，集成 Langfuse 观测、Grafana/OpenTelemetry 指标与告警，并以 MCP 服务器暴露五个只读工具供 Claude Code、Cursor 等 IDE 客户端调用。基础包本地运行，无需模型、API key 或额外 Python 依赖；字段语法覆盖部分英文与西班牙文表达，需解释性判断的内容会被送交人工或 judge。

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

- 确定性检查不调用第二个 LLM，FAIL 可拦截 judge 调用
- 判定记录带签名，可经 sink 存储为 JSONL
- 提供 Langfuse 观测集成与 Grafana/OpenTelemetry 指标、仪表盘与告警配置
- 以 MCP 服务器形式暴露 verify_answer/verify_batch 等五个只读工具

## 适用场景

- 在信用助理等场景核验回答中的数字与字段是否有来源支持
- 为现有 LLM-as-judge 流程前置一层精确检查以减少送判量
- 按 EU AI Act 等治理要求留存带签名的核验证据
- 通过 Grafana 监控回答失败率并设置告警

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L24:  Deterministic
> L182: - **Observation `groundlens.check`:** type `guardrail`. The reasons are its status message, one per line. Its leve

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2524ca14206e` · [字段定义](../../DATASET.md)*
