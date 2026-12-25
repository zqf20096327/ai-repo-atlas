# LeDat98/NexusRAG

⭐ 542 · Python · 推送 2026-12-22 · [GitHub](https://github.com/LeDat98/NexusRAG) · 个人维护

**企业文档问答的混合 RAG 工作区：带引用与图表的智能体检索**

面向上传报告、表格、邮件、录音等文档的团队用户提供问答与研究简报生成：混合检索（bge-m3 向量 + Postgres BM25 RRF + cross-encoder 重排）叠加 LightRAG 知识图谱；智能体可搜索、grep、读文档、做算术并生成证据图表，答案中每个数字可点击溯源到原文段落，模型自行推导的数字单独标注。v2 界面提供多会话、保存提示词、SKILL.md 技能、MCP 连接工具、用量与预算显示。支持 Gemini 与本地 Ollama 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：向量 + BM25 (RRF) + LightRAG 知识图谱 + cross-encoder 重排
- 答案内联引用：数字可点击打开原文页面，自算数字标注为分析
- Deep Research：计划 → 并行文档/网页/Python 工作节点 → 带引用报告
- SKILL.md 技能、MCP 远程工具（允许/审批/关闭策略）与组织市场

## 适用场景

- 对年报、销售台账、邮件等多格式文档做跨文档问答
- 让智能体在表格上运行 Python 计算并生成带出处的图表
- 企业内部部署带 SSO、审计日志与预算控制的文档知识库

## 场景标签

`文档问答` `RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L13: **Upload reports, spreadsheets, e-mails and recordings. Ask a question or commission a research brief. Get a cited 
> L15: NexusRAG combines hybrid retrieval (vectors + BM25 + reranking), a knowledge graph and Claude-Code-style file searc
> L89: - bge-m3 vectors + Postgres BM25 (RRF), then a cross-encoder reranker.

## 星数曲线

```mermaid
xychart-beta
    title "LeDat98/NexusRAG 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 532 --> 543
    line [533, 534, 535, 534, 537, 538, 539, 540, 539, 540, 541, 542, 542]
```

2026-11-26 533 → 2026-12-25 542（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `685d8579a23e` · [字段定义](../../DATASET.md)*
