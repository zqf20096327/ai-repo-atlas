# arminpasalic/vectoria

⭐ 29 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/arminpasalic/vectoria) · [官网](https://vectoria.app) · 个人维护

**浏览器本地文本探索与 RAG 工具：搜索、聚类、引用式问答**

Vectoria 是一款在浏览器内运行的工具，用于探索大规模短文本集合（如调查回复、评论、客服工单）。载入 CSV/Excel/JSON/TXT 文件后，每条文本映射为二维地图上的点并自动聚类，支持关键词与跨 100+ 语言的语义搜索；Ask 功能由浏览器内运行的本地模型回答问题并附 [Doc N] 引用，可点击跳转源文本。数据不上传云端，模型（嵌入与聊天模型）从 Hugging Face 下载后缓存在浏览器存储。另提供 MCP 服务器（33 个工具），供 Claude Desktop、Cursor 等客户端检索与汇总数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内运行：文本地图、自动聚类（UMAP/HDBSCAN）、关键词与语义搜索
- Ask 问答附 [Doc N] 引用并跳转源行，对话可导出 Markdown/JSON/CSV
- MCP 服务器提供 33 个工具供外部 AI 客户端检索与汇总数据集
- 数据与模型全部存储于本地浏览器，不上传服务器

## 适用场景

- 把调查回复或评论聚类成地图并按含义搜索
- 对自己的私人文档提问并获得带出处的回答
- 在 Claude Desktop/Cursor 中通过 MCP 查询本地数据集

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: Vectoria is a tool for exploring large collections of short texts, like survey responses, reviews or support ticket
> L40: Ask finds the most relevant rows and answers with a model running in your browser. Answers cite the rows they used 
> L58: - **Chrome, Edge or Brave** on desktop. WebGPU makes processing and search fast, but they still run on the CPU with

## 星数曲线

```mermaid
xychart-beta
    title "arminpasalic/vectoria 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-14", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-11-24 30 → 2026-12-23 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9f466abec2d5` · [字段定义](../../DATASET.md)*
