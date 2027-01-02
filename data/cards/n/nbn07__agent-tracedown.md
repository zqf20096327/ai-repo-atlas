# nbn07/agent-tracedown

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/nbn07/agent-tracedown) · [官网](https://tracedown-demo.onrender.com/) · 个人维护

**给 AI agent 排障的工具：定位故障步骤并重放验证修复**

读取 Langfuse、Arize Phoenix 或任意 OTLP 导出的失败 trace，回溯定位导致失败的步骤并给出证据与责任判定；重放时早期步骤来自录制记录，从故障步骤起以修改后的 agent 真实运行，并重复三次验证修复有效。诊断默认基于规则、可离线运行，可选接入 LLM judge。提供 Python 与 TypeScript SDK 及 13 个框架适配器，带 Web 应用，单进程 SQLite 启动，可扩展至 Postgres/ClickHouse/Kafka 部署。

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

- 从失败症状回溯到根因步骤，输出证据与责任判定（agent 或用户）
- 修复建议经三次重放验证，检查问题消除且无新问题
- 无代码变更导入 Langfuse / Arize Phoenix / OTLP trace，或一行代码接入 13 个框架
- 默认规则诊断无需 LLM，附公开基准（Who&When、τ-bench）准确率数据

## 适用场景

- 排查 agent 运行中哪一步导致了错误答案
- 验证 prompt 或配置修改后失败是否消除
- 对团队部署统一的 agent 失败诊断与事件分组

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: ### Find the step that caused your AI agent's failure.
> L28: - **Works with what you have.** Import failed runs from Langfuse, Arize Phoenix or any OpenTelemetry exporter with 
> L32: - **Runs without an LLM.** Diagnosis is rules first: instant, free and private. An inexpensive LLM judge is optiona

## 星数曲线

```mermaid
xychart-beta
    title "nbn07/agent-tracedown 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b6a2732aee91` · [字段定义](../../DATASET.md)*
