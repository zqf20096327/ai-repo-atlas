# Nikhil-creat/RetailPulse

⭐ 4 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Nikhil-creat/RetailPulse) · [官网](https://nikhil-creat.github.io/RetailPulse/) · 个人维护

**面向零售场景的端到端分析平台：仓库、预测、RAG 与守护型 Agent**

以合成零售数据构建的端到端分析平台：SQLite 星型模式数据仓库加 5 道数据质量门，提供 RFM 分群、队列留存、购物篮分析、梯度提升需求预测、流失模型与 CNN 图像分类；AI 层包含带引用且不确定时拒答的 RAG 助手与规则规划的可选用 LLM 的工具型 Agent，全部 SQL 路径经只读守卫、PII 掩码与速率限制。提供 FastAPI 式 API、MCP 只读服务器、网页应用与 Streamlit 仪表盘，用 Docker 与 CI 打包，数据全部为固定种子合成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带引用、不确定即拒答的 RAG 与带允许列表校验的工具型 Agent
- 只读 SQL 守卫、PII 掩码、哈希 API key 与防篡改审计链
- 星型模式仓库 + 需求预测/流失模型，附回测与基线对比结果
- 只读 MCP 服务器提供 7 个受守卫工具，供 AI 助手/IDE 调用

## 适用场景

- 为零售数据搭建带质量门的星型模式仓库并做业务分析
- 在受安全守卫约束下通过 API 或 Agent 查询分析与预测结果
- 部署带引用与审计链的内部数据问答助手
- 演示从数据到模型监控（PSI 漂移、模型注册）的完整流程

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: End-to-end retail analytics with a guarded AI layer: a **SQL star-schema warehouse**, business analytics
> L54: |RAG|TF-IDF retrieval, citations, abstains when unsure, optional LLM rewrite|`retailpulse/rag.py`|
> L55: |Agent|Rule planner (+ optional LLM planner validated against an allow-list), step budget, audit|`retailpulse/agent

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/RetailPulse 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c1d9d82be72d` · [字段定义](../../DATASET.md)*
