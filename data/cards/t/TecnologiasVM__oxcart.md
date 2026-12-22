# TecnologiasVM/oxcart

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/TecnologiasVM/oxcart) · [官网](https://oxcart.chat) · 组织维护

**哥斯达黎加邮票知识图谱问答：每句答案均引用出处**

面向哥斯达黎加集邮领域的检索问答系统：Mena 目录以 Neo4j 图存储（819 种邮局发行、2,764 枚邮票），另有 41,126 段扫描文献段落以向量形式存于 Weaviate。问答以西班牙语与英语进行，通过查询改写与 RRF 融合双语检索；LangGraph 流水线以程序比对引用原文、再由模型逐句复核。托管于免费层级，仓库仅含代码与文档，扫描数据不随库分发，无数据时应用启动但报告存储不可达。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每句答案标注目录卡或文献页出处，程序校验引用存在
- 双语检索：查询改写 + 多路检索 + RRF 排序
- 两级引用检查：程序比对引用原文，Claude Haiku 逐句复核
- 151 题评估集与发布前预设通过线

## 适用场景

- 用西语或英语查询哥斯达黎加邮票并获得带出处的回答
- 查询扫描集邮文献中的页面证据
- 需要答案可溯源到目录卡片的历史研究场景

## 场景标签

`知识图谱` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: # Oxcart — a knowledge graph and retrieval system for Costa Rican philately
> L12: Ask about Costa Rican stamps, in Spanish or English, and get an answer in which every sentence cites the
> L38: Two sources: the Mena catalogue, a graph in Neo4j (819 issues, 2,764 stamps), and 41,126 passages of scanned

## 星数曲线

```mermaid
xychart-beta
    title "TecnologiasVM/oxcart 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ee25cb34dfd2` · [字段定义](../../DATASET.md)*
