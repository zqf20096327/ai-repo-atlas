# Jatin-Roopchandani/LORE

⭐ 332 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Jatin-Roopchandani/LORE) · [官网](https://lore.jrvn.site) · 个人维护

**为自有电子书生成知识图谱并逐句引用作答的 AI 阅读器**

LORE 是开源电子书问答应用：将 EPUB/PDF 书籍处理为人物、地点、事件的知识图谱（Kuzu + LanceDB），回答中每句话引用原文段落，并有二次校验剔除无依据内容；按用户设定的阅读进度在检索层截断，避免剧透。支持通过 Docker 自托管或托管 beta 使用，模型可选 Gemini/Claude/OpenAI 或本地运行时；另提供 MCP 服务器供 Claude 客户端调用。限制：仅支持 EPUB/PDF 上传，长系列处理耗时较长。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐句引用原文并经二次校验的答案生成
- 按每本书阅读进度在检索层截断的防剧透机制
- GraphRAG 管线：LLM 抽取→实体消解→Kuzu 图谱+LanceDB 向量
- MCP 服务器，可从 claude.ai/Claude Desktop/Claude Code 查询书库

## 适用场景

- 边读小说边提问且不越过当前章节剧透
- 跨系列追问角色弧线与世界设定的演变
- 点击引用跳回原文核对答案依据

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: LORE is an open-source AI reader for your e-books. It turns each book into a
> L33: - **Bring your own model.** Gemini (the free tier works), Claude or OpenAI for reading and writing; embeddings run 

## 星数曲线

```mermaid
xychart-beta
    title "Jatin-Roopchandani/LORE 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 28 --> 359
    line [55, 56, 186, 226, 244, 258, 273, 287, 292, 293, 296, 298, 316, 322, 325, 326, 327, 328, 329, 332, 332]
```

2026-11-24 55 → 2026-12-23 332（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1ed8b10de066` · [字段定义](../../DATASET.md)*
