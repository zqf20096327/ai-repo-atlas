# saqrianoo/Pagelore

⭐ 10 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/saqrianoo/Pagelore) · [官网](https://saqrianoo.github.io/Pagelore/) · 个人维护

**给 AI 应用接入文件/网页/S3 检索并返回带引用片段的 RAG 后端**

基于 FastAPI + PostgreSQL 的检索后端：把文档、网页、S3 存储和原始文本抽取、分块、嵌入后写入向量数据库，应用发送查询即返回带引用（页码/章节/时间戳）的相关片段。仅提供语义检索层，本身不用 LLM 回答问题；支持 24 种加载器、12 种分块策略、混合检索、13 个重排序器、图 RAG、查询改写、按文档权限过滤及内置评测（hit rate/MRR/nDCG），向量库、嵌入模型与重排器均可配置替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 种加载器与 266 种文件扩展，含 OCR 与音视频转录
- 向量/BM25/混合检索（RRF 融合）+ 13 个重排器
- 9 个向量数据库与 18 个嵌入提供方可配置切换
- 内置评测：自建测试问题对比检索设置（hit rate、MRR、nDCG 等）

## 适用场景

- 给我的聊天机器人或 Agent 接一个带引用来源的知识检索后端
- 把公司文档和 S3 资料批量入库并按用户权限控制可见范围
- 在自己的数据上对比不同检索配置的效果指标

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: Pagelore is a RAG backend built on FastAPI. Give it documents of almost any
> L34: Pagelore is **the semantic layer only: it never uses an LLM to answer
> L38: configuration.

## 星数曲线

```mermaid
xychart-beta
    title "saqrianoo/Pagelore 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-22", "2026-12-24"]
    y-axis "stars" 4 --> 11
    line [5, 7, 8, 9, 10, 10]
```

2026-12-06 5 → 2026-12-24 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9fe2504404c` · [字段定义](../../DATASET.md)*
