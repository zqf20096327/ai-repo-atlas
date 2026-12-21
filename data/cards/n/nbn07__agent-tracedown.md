# nbn07/agent-tracedown

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/nbn07/agent-tracedown) · [官网](https://tracedown-demo.onrender.com/) · 个人维护

**给 AI agent 团队定位失败步骤并提供修复重放验证的工具**

Tracedown 是 agent 运行的根因诊断层：从 Langfuse、Arize Phoenix 或任意 OTLP 导出导入失败 trace，回溯到引发失败的步骤并给出证据与责任判定；支持从断点用修复重放并三次验证修复有效，输出 AI stack trace。诊断默认基于规则，可不依赖 LLM；另提供可选 LLM judge 与 Python/TypeScript SDK、13 个框架的一行接入。Apache-2.0，自托管，从 SQLite 单进程扩展到 Postgres/ClickHouse/Kafka 部署。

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

- 回溯失败 trace 到根因步骤，输出证据、责任判定与 AI stack trace
- 从断点重放修复并三次验证（tdn.try_fixes），重放期间不真实执行工具
- 诊断规则优先，无 LLM 也可运行；可选 LLM judge
- 在公开人工标注基准（Who&When、τ-bench）上发布准确率数据

## 适用场景

- 排查多步 agent 运行中哪一步导致答案错误
- 将既有 Langfuse/OTel trace 导入做离线诊断
- 向团队交付 agent 可观测平台，含事故分组与成本统计

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Your tracing tool shows what your agent did. Tracedown tells you which step broke it, shows the evidence, suggests a
> L28: - **Works with what you have.** Import failed runs from Langfuse, Arize Phoenix or any OpenTelemetry exporter with 
> L105: Beyond single runs, Tracedown checks each claim in an answer against its sources, compares runs across prompt and 

## 星数曲线

```mermaid
xychart-beta
    title "nbn07/agent-tracedown 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `037fcc5a9221` · [字段定义](../../DATASET.md)*
