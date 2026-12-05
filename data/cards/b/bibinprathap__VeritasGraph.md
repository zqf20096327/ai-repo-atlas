# bibinprathap/VeritasGraph

⭐ 328 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bibinprathap/VeritasGraph) · [官网](https://bibinprathap.github.io/VeritasGraph/studio/) · 个人维护

**本地运行的知识图谱 GraphRAG 框架：答案带可核验引证**

基于知识图谱的 GraphRAG 与 Agent 框架，写入时为每个实体和关系保存来源 chunk，读取时校验答案引证与检索来源是否一致，不一致标记 grounded:false，无匹配实体时拒绝回答。提供本体治理流程（proposed→certified→deprecated）、本体编译器、SHA-256 链式审计日志、PII 处理策略与角色权限。Studio、MCP 服务器和 CLI 共享同一引擎与存储；支持 Postgres/MySQL/DuckDB 等结构化数据源的语义层问答。Python 3.10+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 答案引证与检索来源的严格校验与显式拒答（abstention）
- 本体治理与编译器：实体去重、谓词规则检查、可审阅的合并建议
- SHA-256 哈希链审计日志、快照与实体合并
- PII 策略（tag/redact/reject）与 bearer token 角色权限

## 适用场景

- 企业内部文档上构建带来源引证的知识图谱问答
- 面向 IDE 的 MCP 服务器接入 agent 工作流
- 医疗等场景下可审计的受治理问答
- 自然语言查询已接入的数据库并生成受控 SQL

## 场景标签

`RAG` `知识图谱` `Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L1: # VeritasGraph — The Governed, On-Prem GraphRAG & Agent Framework
> L125: - **Attribution is a data model, not a prompt.** Provenance is stored at write time: every entity and relation kee
> L203: Beyond documents, VeritasGraph can govern **databases**. Install with `pip install -e ".[structured]"` and set `VG

## 星数曲线

```mermaid
xychart-beta
    title "bibinprathap/VeritasGraph 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 324 --> 329
    line [326, 325, 326, 327, 326, 327, 328, 328]
```

2026-11-02 326 → 2026-12-05 328（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a97add2ab5a3` · [字段定义](../../DATASET.md)*
