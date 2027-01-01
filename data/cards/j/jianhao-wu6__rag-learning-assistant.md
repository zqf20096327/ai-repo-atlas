# jianhao-wu6/rag-learning-assistant

⭐ 17 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/jianhao-wu6/rag-learning-assistant) · 个人维护 · 中文 README

**面向 RAG 学习者的问答助手：全链路检索增强生成实践**

基于 Datawhale all-in-rag 教程（29 篇、338 个文本块）构建的问答系统，实现查询路由、查询改写、混合检索（bge-small-zh-v1.5 稠密向量 + BM25）、RRF 融合、Rerank 精排与父子文档召回，最终由 DeepSeek API 生成回答。提供 Streamlit 界面实时展示路由、过滤、检索文档块与耗时，也支持命令行交互。知识库可替换为任意 .md 目录；生成依赖 DeepSeek API Key，需先克隆上游仓库获取教程文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索（稠密+BM25）+ RRF 融合 + Rerank 精排 + 父子文档召回的完整链路
- Streamlit 界面实时展示路由结果、章节过滤、检索文档块与耗时
- 规则路由替代 LLM 路由，模糊问题才触发 LLM 改写
- 知识库可替换：修改 data_path 指向任意 .md 目录

## 适用场景

- 学习并实践 RAG 检索优化技术的完整流程
- 对 all-in-rag 教程内容进行问答式查阅
- 以自己的 .md 文档为知识库搭建问答系统
- 对照 20 题评测观察不同检索策略的效果差异

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: 基于 all-in-rag 教程文档（29 篇、338 个文本块）构建的 **RAG（检索增强生成）学习问答系统**，把 RAG 的完整优化链路落地为一个可交互、可追溯的作品。
> L11: - **完整 RAG 优化链**：`查询路由 → 查询改写 → 章节过滤 → 混合检索 → RRF 融合 → Rerank 精排 → 父子文档召回 → 生成`
> L61: 复制 `.env.example` 为 `.env`，并填入 DeepSeek API Key：

## 星数曲线

```mermaid
xychart-beta
    title "jianhao-wu6/rag-learning-assistant 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-16", "2027-01-01"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-02 13 → 2027-01-01 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `92e1c8a65309` · [字段定义](../../DATASET.md)*
