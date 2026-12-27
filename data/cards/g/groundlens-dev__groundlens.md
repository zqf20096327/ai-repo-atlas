# groundlens-dev/groundlens

⭐ 259 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/groundlens-dev/groundlens) · [官网](https://groundlens.dev) · 组织维护

**面向 AI 回答的确定性校验引擎：核对数字、日期与结构化字段**

以 Rust 引擎实现的确定性验证库：将 AI 回答中的数字、计算、日期与结构化字段对照来源记录核对，输出 PASS/REVIEW/FAIL 判定与签名记录，供 AI 治理与审计留存。不依赖第二个 LLM，基础包本地运行无需模型、API key 或额外 Python 依赖；可配 judge 策略让精确检查先行、FAIL 即拦截 judge 调用。通过 Langfuse、OpenTelemetry/Grafana 观测，暴露 MCP 只读工具，并提供 ClawHub 技能。字段语法覆盖有限的英文与西班牙语表达。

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

- 确定性核对，无第二个 LLM，输出 PASS/REVIEW/FAIL 与签名记录
- judge 策略：精确检查先行，FAIL 阻止调用 judge
- 批处理一次核对 1–32 条草稿，JSONL sink 存储签名记录
- 集成 Langfuse、OpenTelemetry/Grafana，并提供 MCP 五个只读工具

## 适用场景

- 上线前校验智能体回答中的数字与来源记录是否一致
- 在 LLM 评测流水线中先做精确检查以减少 judge 调用
- 为 AI 治理合规留存带签名的判定证据
- 通过 Grafana 指标与告警监控回答失败率

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12:  Check figures, calculations, dates and structured fields against sources. No second LLM. Apply your policy and kee
> L54: Python 3.10 or later. The base package runs locally without a model, API key or additional Python dependencies.
> L178:  Trace decisions and evidence · <code>pip install "groundlens[langfuse]"</code>

## 星数曲线

```mermaid
xychart-beta
    title "groundlens-dev/groundlens 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13 --> 281
    line [35, 57, 75, 95, 126, 158, 186, 216, 247, 259, 259]
```

2026-12-16 35 → 2026-12-27 259（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `541861b1c046` · [字段定义](../../DATASET.md)*
