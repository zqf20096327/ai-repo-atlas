# RaguTeam/RAGU

⭐ 154 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/RaguTeam/RAGU) · [官网](https://raguteam.github.io/web) · 组织维护 · 中文 README

**模块化 GraphRAG 框架：把文本转成知识图谱并查询**

RAGU 是一个从原始文本构建知识图谱并在其上回答问题的 Python 框架。文本经 LLM 抽取为 NEREL 本体（29 实体、49 关系类型）定义的实体与关系，再用 Leiden 算法聚类社区；检索提供局部图邻域、全局社区摘要、朴素向量 RAG、混合引擎四种策略，外加查询规划包装器将复杂问题分解为子查询。异步批处理嵌入与限流客户端贯穿全程，可在笔记本与服务器间迁移；支持 HTTP 服务部署、Prompt 覆盖与 few-shot 抽取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种检索策略（局部/全局/朴素向量/混合）加查询规划包装器
- NEREL 本体类型化抽取与 Leiden 社区检测，支持主题性问题
- 单步与两-stage LLM 抽取管线，支持 few-shot 与自定义 Prompt
- 限流、重试、缓存的异步客户端，Settings 可序列化持久化

## 适用场景

- 把文档语料构建成知识图谱并做图检索问答
- 对宽泛的语料级主题问题做全局社区摘要式回答
- 以 HTTP 服务形式对外提供预构建图谱的问答接口
- 需要自定义抽取类型或 Prompt 的 RAG 流水线开发

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: RAGU builds a knowledge graph from raw text and answers questions over it. It is
> L99: RAGU ships four retrieval strategies plus a query-planning wrapper. Each engine
> L307:       title={RAGU: A Multi-Step GraphRAG Engine with a Compact Domain-Adapted LLM},

## 星数曲线

```mermaid
xychart-beta
    title "RaguTeam/RAGU 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 149 --> 155
    line [150, 151, 152, 154, 154]
```

2026-12-02 150 → 2026-12-31 154（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7cd24db1cb11` · [字段定义](../../DATASET.md)*
