# FengZhenfei/carrel

⭐ 770 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/FengZhenfei/carrel) · 个人维护 · 中文 README

**自托管的 AI agent 知识库：文档解析、检索与知识图谱**

Carrel 是面向 AI agent 的自托管知识库，自动化文档解析、索引与检索，可选构建知识图谱。agent 通过其 search API 获取原文片段、图片与图谱证据后自行生成回答。支持 PDF/Word/表格/代码等多种格式解析，混合检索（向量+关键词+图谱+视觉），保留来源、时间与冲突信息。Standard 版依赖 Qdrant/OpenSearch/Neo4j，Light 版用内嵌 LanceDB/DuckDB；Docker Compose 部署，附 Web 控制台与 Claude Code/Codex 可用的 search skill。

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

- 混合检索：向量、关键词、图谱与视觉搜索加 rank fusion
- 知识图谱保留来源、时间信息与冲突指示，支持版本对比与修订
- Standard（Qdrant/OpenSearch/Neo4j）与 Light（内嵌 LanceDB/DuckDB）两种部署版
- 捆绑 carrel-search skill 接入 Claude Code 与 Codex

## 适用场景

- 让 agent 检索产品文档、研究报告、合同等不断更新的文件集合
- 自托管场景下搭建带来源与时间信息的知识库
- 为 agent 提供可追溯证据与知识图谱关系的检索服务

## 场景标签

`文档解析` `知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Carrel is a self-hosted knowledge base for AI agents. It automates document
> L17: search skill connects agents such as Claude
> L39: - **Agent access:** search through an API, fetch surrounding text or original

## 星数曲线

```mermaid
xychart-beta
    title "FengZhenfei/carrel 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 429 --> 842
    line [463, 801, 803, 805, 804, 806, 807, 808, 799, 794, 770, 770]
```

2026-11-07 463 → 2026-12-07 770（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9439975b58ae` · [字段定义](../../DATASET.md)*
