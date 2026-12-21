# Mohith-akash/Global-News-Intel-Platform

⭐ 30 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Mohith-akash/Global-News-Intel-Platform) · [官网](https://global-news-intel-platform.streamlit.app/) · 个人维护

**基于 GDELT 的地缘政治新闻数据平台，带 AI 问答**

从 GDELT 提取每日约 10 万条全球新闻事件的服务器端 ELT 管线：Polars 解析、Great Expectations 在入库前校验、Dagster 每小时调度加载到 MotherDuck，dbt 每周构建并测试五张集市表；嵌入由 Voyage AI 每 12 小时生成。前端为 Streamlit 仪表盘，AI 聊天支持 SQL（路由到测试过的查询模板）与 RAG 两种模式，回答由 Cerebras 生成并缓存一小时。基础设施使用免费层，运行成本为每月数美元的 LLM 额度；需 Python 3.10+ 与三个 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ELT 管线：Polars 解析 + Great Expectations 校验 + Dagster 小时级调度 + dbt 每周构建与测试
- 双模式 AI 聊天：RAG（关键词+向量检索）与路由到测试模板的 SQL 模式
- Cerebras 批处理修复标题并带幻觉防护
- 免费层基础设施， MotherDuck 原生向量搜索替代独立向量库

## 适用场景

- 用自然语言查询 3000 万+地缘政治新闻事件
- 查看全球新闻的情绪分析与趋势追踪
- 参考低成本数据工程管线的架构实现

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Serverless ELT pipeline that ingests, processes, and visualizes about 100,000 global news events a day from the GDEL
> L38: 7. **Serve:** Streamlit dashboard with dual-mode AI chat (SQL + RAG)
> L54: |AI chat|Two modes: RAG (keyword and vector search in one query batch) and a SQL mode that routes questions to test

## 星数曲线

```mermaid
xychart-beta
    title "Mohith-akash/Global-News-Intel-Platform 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `52bc9a42a3df` · [字段定义](../../DATASET.md)*
