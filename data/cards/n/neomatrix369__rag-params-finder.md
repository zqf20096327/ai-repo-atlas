# neomatrix369/rag-params-finder

⭐ 22 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/neomatrix369/rag-params-finder) · 个人维护

**RAG 参数扫描评测工具：用数据选最优配置**

在编写 RAG 应用之前运行参数扫描的实验工具：用户提供数据与问题，工具遍历嵌入模型×分块方法×检索方法的笛卡尔组合，存储检索得分并排名，输出各配置的对比结果。支持 MongoDB Atlas、Postgres/pgvector、Elasticsearch、Redis 四个向量库，嵌入可走 Voyage AI（托管）、本地 sentence-transformers（无 API key）、SIE 与 DoubleWord 批量 API。评测路径不调用 LLM，仅嵌入检索。后端 FastAPI + Python 3.12，前端 React + TypeScript，含 CLI 与仪表盘。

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

- 一条 YAML 配置运行 N 组嵌入×分块×检索组合的笛卡尔扫描
- 5 种分块方法（Fixed/Recursive/Token/Sentence/Semantic）与 3 种检索方法（Dense/BM25/Hybrid RRF）
- 本地路径完全离线运行（all-MiniLM-L6-v2，无需 API key），评测过程不调用 LLM
- 实验管理支持暂停/恢复/取消，结果跨会话持久保存

## 适用场景

- 在开发 RAG 应用前用真实数据验证哪种嵌入与分块组合效果最好
- 对比多个向量数据库在自己数据上的检索表现
- 离线环境下用本地嵌入模型完成检索参数调优

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L38: **RAG parameter sweep experimentation tool** — systematically evaluate embedding models, chunking strategies, and r
> L165: - **Cartesian sweep**: one YAML config → N models × M methods × P sizes × Q overlaps runs

## 星数曲线

```mermaid
xychart-beta
    title "neomatrix369/rag-params-finder 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e18241320a66` · [字段定义](../../DATASET.md)*
