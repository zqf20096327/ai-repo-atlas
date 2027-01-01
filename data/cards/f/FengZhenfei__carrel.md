# FengZhenfei/carrel

⭐ 431 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FengZhenfei/carrel) · 个人维护 · 中文 README

**为 AI agent 提供自托管知识库与检索服务的基础设施**

Carrel 是一个自托管知识库服务，自动完成文档解析、索引构建与检索，可选构建知识图谱，通过 API 向 Claude Code、Codex 等 agent 返回来源段落、图像与图谱证据，由 agent 自行生成回答。支持 PDF/Word/代码等格式的解析、向量/关键词/图/视觉混合检索、增量图更新与时间范围证据标注。提供 Standard（Qdrant/OpenSearch/Neo4j）与 Light（内嵌 LanceDB/DuckDB）两种部署版本，通过 Docker Compose 部署，附 Web 控制台与检索技能（skill）。模型服务需自行配置端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：向量、关键词、图与视觉搜索，带重排与排序融合
- 知识图谱抽取保留来源、时间与冲突信息，支持版本比较与修订
- 自带 carrel-search 技能接入 Claude Code 与 Codex，也提供 REST API
- Standard/Light 两种存储版本部署

## 适用场景

- 让 agent 检索产品文档、研究资料、合同或会议纪要等持续变化的文件
- 为团队文档构建带来源与时间信息的知识图谱
- 自托管环境下为本地 agent 提供检索 API

## 场景标签

`RAG` `文档解析` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: Carrel is a self-hosted knowledge base for AI agents. It automates document
> L17: search skill connects agents such as Claude
> L59: Carrel uses MinerU and native parsers for ingestion. Standard uses Qdrant,

## 星数曲线

```mermaid
xychart-beta
    title "FengZhenfei/carrel 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 394 --> 835
    line [799, 794, 770, 771, 714, 713, 477, 473, 467, 435, 430, 431, 431]
```

2026-12-02 799 → 2027-01-01 431（-368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6e9462acf4be` · [字段定义](../../DATASET.md)*
