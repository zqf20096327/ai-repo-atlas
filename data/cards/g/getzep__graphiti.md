# getzep/graphiti

⭐ 33,778 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/getzep/graphiti) · [官网](https://help.getzep.com/graphiti) · 组织维护

**为 AI Agent 构建时序知识图谱的 Python 框架**

Graphiti 是构建和查询时序上下文图谱的开源 Python 框架：从结构化与非结构化数据增量构建图谱，事实带时间有效窗口并保留到原始数据（episode）的溯源，支持 Pydantic 定义或数据涌现的本体，检索采用语义嵌入 + BM25 关键词 + 图遍历的混合方式且无需完整重算。需自备图数据库（Neo4j/FalkorDB/Neptune/Relate）与 LLM/embedder API key。Zep 是其上的企业托管服务，二者定位不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 38,64 位贡献者
- 涨星:近 1 天 **+80**(自 20261016 起算)
- 安装:pypi 包 `graphiti-core` 月下载 619,128
- 平台:WINDOWS · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 事实带时间有效窗口，变更时旧事实失效而非删除，支持历史时点查询
- 每个实体与关系溯源到 episode 原始数据
- 混合检索：语义嵌入 + BM25 + 图遍历，不依赖 LLM 摘要
- 增量构建：新数据即时集成，无批量重算

## 适用场景

- 为 Agent 构建随交互演化的记忆图谱
- 对频繁变化的业务数据做时间维度检索
- 需要精确历史查询的上下文感知应用

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: Graphiti is a framework for building and querying temporal context graphs for AI agents. Unlike static knowledge gr
> L69: Graphiti is an open-source Python framework for building and querying temporal context graphs. You supply the graph
> L91: |**Graph database**|Konig, Zep's graph database service, built for millions of context graphs with low-latency retr

## 星数曲线

```mermaid
xychart-beta
    title "getzep/graphiti 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 32925 --> 33855
    line [33002, 33038, 33089, 33120, 33144, 33173, 33182, 33207, 33243, 33282, 33309, 33326, 33349, 33381, 33436, 33465, 33494, 33513, 33528, 33566, 33594, 33641, 33668, 33681, 33695, 33733, 33778]
```

2026-11-24 33,002 → 2026-12-23 33,778（+776）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2bd765c1ce07` · [字段定义](../../DATASET.md)*
