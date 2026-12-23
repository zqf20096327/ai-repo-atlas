# EasyRoc/edu-rag

⭐ 78 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/EasyRoc/edu-rag) · [官网](https://github.com/EasyRoc/edu-rag) · 个人维护 · 中文 README

**面向 K12 教育场景的本地 RAG 问答框架：基于教材教辅库答疑**

基于 FastAPI + LangGraph + Milvus Lite + BM25 + RRF 的本地 RAG 系统，面向 K12 教材、教辅和校本资料。流程覆盖意图分类、多策略召回（direct/multi_query/decomposition）、CrossEncoder 重排与检索门控，证据不足时拒答而不进入 LLM 生成；支持 PDF/Markdown/TXT 上传入库、SQL 数据源导入、RAGAS 答案评估与独立检索评估。通过 ./edu-rag CLI 脚本完成初始化、启动与管理，提供 REST/SSE 接口与 Web 控制台。README 声明适合本地开发、演示与中小规模单机场景，生产环境需补齐认证、租户隔离与迁移方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：Milvus 稠密 + BM25 稀疏 + RRF 融合，配 CrossEncoder 重排与检索门控
- 低质量拒答机制：证据不足不进入 LLM 生成
- RAGAS 答案评估 + 独立检索评估与门控阈值校准
- 支持复杂问题分解为子问题并并行生成子答案后合成

## 适用场景

- 用教材教辅文档搭建本地学科答疑系统
- 给学校或教育项目快速部署知识库问答服务
- 对 RAG 检索质量做评估与门控阈值校准

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: # Edu-RAG：K12 教育知识库问答系统
> L3: Edu-RAG 是一个面向 K12 教材、教辅和校本资料的本地 RAG 系统。它使用 **FastAPI** 提供 REST/SSE 接口，使用 **LangGraph** 编排问答流程，使用 **Milvus Lite + BM2
> L87: |意图分类|教育问题进入 RAG；非教育问题进入 `chitchat` 分支|

## 星数曲线

```mermaid
xychart-beta
    title "EasyRoc/edu-rag 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 67 --> 79
    line [68, 69, 70, 71, 72, 74, 75, 76, 77, 78, 78]
```

2026-11-24 68 → 2026-12-23 78（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `202db1fcd47e` · [字段定义](../../DATASET.md)*
