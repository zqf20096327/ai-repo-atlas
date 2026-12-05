# scub-france/docling-Studio

⭐ 284 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/scub-france/docling-Studio) · [官网](https://pier-jean-docling-studio.hf.space/) · 组织维护 · 中文 README

**PDF 解析与 MCP 问答服务：让 AI agent 按需引用文档段落**

基于 Docling 的文档解析服务：导入 PDF 后解析出标题、段落、表格与图片，并在页面上绘制各元素边框，配合文档树逐项查看。通过 MCP 向 Claude、Cursor 等客户端提供文档读取接口，agent 在 token 预算内只读取所需章节，引用经服务器核验的精确段落，不使用切块、嵌入或向量库。提供 Docker 镜像运行，无需 GPU；问答可用本地 Ollama 模型，支持导出 Markdown 与 Docling JSON。MCP 端口默认无鉴权，需自行保持私用。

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

- 解析 PDF 并在页面上绘制每个元素（标题/段落/表格/图片）的边框
- 通过 MCP 供 AI agent 按 token 预算读取并引用经服务器核验的段落
- 无 chunks、无 embeddings、无向量库的检索方式
- 支持本地 Ollama 模型问答并展示推理步骤

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端引用本地 PDF 中的确切内容
- 逐元素检查 Docling 对 PDF 的解析结果
- 在本地环境下对文档进行问答

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: See what Docling extracts from your PDFs: every title, paragraph, table and picture, with its box drawn on the page
> L31: - Lets AI agents read and cite your documents over MCP (on by default, no authentication: keep port 3000 private; s

## 星数曲线

```mermaid
xychart-beta
    title "scub-france/docling-Studio 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-05"]
    y-axis "stars" 266 --> 285
    line [268, 267, 271, 272, 273, 277, 278, 280, 281, 283, 284, 284]
```

2026-11-02 268 → 2026-12-05 284（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `40b868822050` · [字段定义](../../DATASET.md)*
