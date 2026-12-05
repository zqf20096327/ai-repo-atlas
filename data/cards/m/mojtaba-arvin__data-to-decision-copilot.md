# mojtaba-arvin/data-to-decision-copilot

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mojtaba-arvin/data-to-decision-copilot) · 个人维护

**只读数据分析 copilot：自然语言问题转为可审计查询与决策依据**

本地运行的只读分析工具，将自然语言问题转成经 AST 校验的 SQL（SQLGlot）并在 DuckDB 上有界执行，为每个指标生成带查询/结果摘要与来源溯源的证据记录，持久化到本地 SQLite 追加式日志，并支持人工提交决策建议（须含主张、权衡与反转条件）。提供 CLI、REST、MCP stdio 与浏览器界面，支持英文/波斯文与 RTL。默认为确定性语法规划器，--provider ollama 可接入本地模型生成结构化 QueryPlan，模型输出不直接成为 SQL。定位为可信单租户本地部署，不支持多租户与非受信网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成的 SQL 经 AST 校验并约束为单条只读查询
- 证据与决策追踪带摘要链验证与来源/模式溯源，append-only 持久化
- 证据不足时输出显式 abstention 而非编造答案
- CLI/REST/MCP 共享同一服务实现，REST 默认绑定 loopback 并要求 TLS

## 适用场景

- 对本地 CSV/Parquet/DuckDB 数据做自然语言查询且要求可溯源
- 为分析结论留存可独立核验的证据链与决策追踪
- 在无外部 API 的本地环境用 Ollama 生成查询计划

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: An open-source, read-only analytics copilot that turns natural-language questions into evidence-backed answers and e
> L27: - Phase 13 local Ollama provider using JSON Schema output, bounded non-streaming generation, finite timeouts, and l
> L163: into the local structured-plan provider. All query paths remain read-only and

## 星数曲线

```mermaid
xychart-beta
    title "mojtaba-arvin/data-to-decision-copilot 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e45d5d13b862` · [字段定义](../../DATASET.md)*
