# Jatin-Roopchandani/LORE

⭐ 337 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Jatin-Roopchandani/LORE) · [官网](https://lore.jrvn.site) · 个人维护

**自托管 AI 阅读器：电子书转知识图谱，逐句引用回答且不剧透**

开源电子书阅读与问答应用：将 EPUB/PDF 解析为角色、地点、事件的知识图谱（Kuzu+LanceDB），问答时逐句附原文引用并二次校验剔除无依据内容。按用户设定的阅读进度在检索层做章节前过滤，避免模型读到未读内容。支持 Docker 自托管与托管 beta，提供 CLI（ingest/process/ask）与 MCP server，可被 Claude 等客户端调用。按书处理耗时较长，且书籍须可上传为 EPUB 或 PDF。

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

- 逐句引用原文并二次校验的问答管线（GraphRAG：Kuzu 图谱+LanceDB 向量）
- 按阅读进度的章节级剧透防护，在检索层强制生效
- MCP server 接入 claude.ai、Claude Desktop、Claude Code
- 支持 Gemini/Claude/OpenAI 或本地模型（llama.cpp、vLLM、LM Studio、Ollama）

## 适用场景

- 阅读长篇小说或系列时提问角色与世界观且不被剧透
- 跨系列追踪角色变化与人物关系
- 用 Claude 客户端检索和提问自己的电子书库

## 场景标签

`知识图谱` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: LORE is an open-source AI reader for your e-books. It turns each book into a
> L33: - **Bring your own model.** Gemini (the free tier works), Claude or OpenAI for reading and writing; embeddings run 
> L104: LORE runs an MCP server, so Claude can search your library and ask LORE

## 星数曲线

```mermaid
xychart-beta
    title "Jatin-Roopchandani/LORE 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 215 --> 348
    line [226, 244, 258, 273, 287, 292, 293, 296, 298, 316, 322, 325, 326, 327, 328, 329, 332, 333, 334, 336, 337, 337]
```

2026-11-29 226 → 2026-12-28 337（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `85dfd122915f` · [字段定义](../../DATASET.md)*
