# Zhucheng-Pan/suzhou-talent-policy-rag

⭐ 5 · Python · 推送 2026-12-06 · [GitHub](https://github.com/Zhucheng-Pan/suzhou-talent-policy-rag) · 个人维护 · 中文 README

**面向留学生的苏州人才政策带出处 RAG 问答系统**

基于检索增强生成的中文政策问答系统：用户自然语言提问，系统从整理成知识库的政策文件中检索相关条文，交由大模型生成回答，每条关键信息标注可展开核对原文出处。检索采用向量（bge-small-zh + FAISS）与 BM25 混合、城市元数据过滤、Cross-Encoder 重排序，并提供可选的 HippoRAG 式知识图谱抽取与图检索。附 75 题人工标注评测集与 Recall@k、MRR 指标，界面为 Streamlit，需要 DeepSeek API Key 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索（向量 + BM25 + RRF 融合）+ 城市过滤 + Cross-Encoder 重排序
- 回答中每条关键信息标注 [1][2] 出处，可展开核对原文
- 可选知识图谱：LLM 抽取实体关系、Schema 硬校验、个性化 PageRank、可视化编辑
- 75 题评测集覆盖多跳、版本、城市混淆等题型，量化对比 6 种检索方案

## 适用场景

- 查询学历认证、人才落户、租房补贴等政策并核对原文出处
- 对比不同检索方案在中文政策语料上的召回效果
- 参考其做法搭建带出处标注的政策/文档问答系统

## 场景标签

`文档问答` `RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: 基于 RAG（检索增强生成）的中文政策问答系统。用户用自然语言提问，系统从政策文件中检索相关条文，交给大模型生成回答，**每条关键信息都标注出处**，并可以展开查看原文。
> L16: - **混合检索 + 城市过滤 + 重排序**：向量检索与 BM25 关键词检索融合，按问题中提到的城市过滤，再用 Cross-Encoder 精排
> L42: |生成|DeepSeek API（`deepseek-flash`，OpenAI 兼容接口，关闭思考模式），temperature = 0.1|

## 星数曲线

```mermaid
xychart-beta
    title "Zhucheng-Pan/suzhou-talent-policy-rag 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-07 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5b04bba0e2ae` · [字段定义](../../DATASET.md)*
