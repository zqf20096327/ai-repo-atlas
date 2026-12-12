# SwampertR/hanyue-insight

⭐ 11 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/SwampertR/hanyue-insight) · [官网](https://hanyue.icu/) · 个人维护 · 中文 README

**面向金融企业的 ChatBI 问数、数据治理与 RAG 知识图谱平台**

整合结构化金融数仓与非结构化金融文档的数据工作台：语义层 ChatBI 通过结构化语义规划加确定性 SQL 编译器将自然语言转为受控只读 SQL；提供只读 SQL 沙箱、动态 PII 脱敏与 EXPLAIN 执行计划评分；金融智库基于 LangGraph SSE 编排，采用 BGE 向量加 HyDE 双路检索与可选 MCP 联网三路融合，并构建可下钻原文的四层知识图谱；附带血缘星图、YAML 语义层热部署与 12 题基准评测集定时巡检。Docker Compose 一键部署，本地开发支持零配置 SQLite 演示模式。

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

- 语义规划 + 确定性 SQL 编译器的 ChatBI，配只读事务与 5s 超时防线
- 0-Token FAQ 直达通道与预验证结论缓存
- BGE + HyDE 双路检索、MCP 联网三路融合 + RRF + Rerank
- 只读 SQL 沙箱阻断 DDL/DML/多语句/盲注，支持 6 类 PII 动态脱敏

## 适用场景

- 业务人员用自然语言查询金融指标并导出 CSV
- 为生产库提供只读 SQL 沙箱与敏感字段脱敏审计
- 构建金融年报/研报的混合检索与知识图谱
- 可视化维护指标口径与表依赖血缘

## 场景标签

`数据分析` `RAG` `知识图谱` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **企业级金融智能问数（ChatBI） · 数据中台治理（血缘 / SQL 沙箱 / 动态脱敏） · 金融智库混合 RAG 与知识图谱一体化平台**
> L28: |**1. 语义层 ChatBI（零幻觉查数）**|杜绝大模型裸写 SQL 导致的口径漂移与注入风险|结构化语义规划（`Metric` + `Dimension` + `Filter`）→ 确定性 SQL 编译器 → `START

## 星数曲线

```mermaid
xychart-beta
    title "SwampertR/hanyue-insight 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-12-03 9 → 2026-12-12 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `66f3e37cfc80` · [字段定义](../../DATASET.md)*
