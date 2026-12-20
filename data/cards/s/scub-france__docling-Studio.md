# scub-france/docling-Studio

⭐ 286 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/scub-france/docling-Studio) · [官网](https://pier-jean-docling-studio.hf.space/) · 组织维护

**PDF 结构化解析与检查工具，让 AI agent 按需读取并引用文档段落**

基于 Docling 的文档解析与检查工具：对 PDF 运行 Docling，在页面上标出每个标题、段落、表格与图片的位置框，支持人工修正解析结果并保留编辑历史，导出 Markdown 或 Docling JSON。通过 MCP 服务让 AI agent 在 token 预算内按需读取文档章节，并引用经服务端核验的原文段落。不使用切块、嵌入或向量库。Docker 单命令运行，无需 GPU；问答功能可用本地模型（Ollama）开启。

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

- 运行 Docling 解析 PDF，标出每个元素在页面上的位置框
- AI agent 经 MCP 按需读取章节并引用服务端核验的原文段落，无切块/嵌入/向量库
- 可人工修正解析的文本与结构，保留编辑历史，导出 Markdown 或 Docling JSON
- 问答功能支持本地模型（Ollama），MCP 服务默认开启且无鉴权，可在设置中关闭

## 适用场景

- 检查 Docling 对 PDF 的解析结果并人工修正
- 让 Claude、Cursor 等 MCP 客户端按需读取并引用文档内容
- 将 PDF 解析结果导出为 Markdown 或 Docling JSON

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L26: - Runs Docling on your PDFs, in the container or on your own Docling Serve server.
> L32: - Lets AI agents read and cite your documents over MCP (on by default, no authentication: keep port 3000 private; s

## 星数曲线

```mermaid
xychart-beta
    title "scub-france/docling-Studio 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 277 --> 287
    line [278, 280, 281, 283, 284, 283, 284, 285, 286, 286]
```

2026-11-21 278 → 2026-12-20 286（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `041368f95de6` · [字段定义](../../DATASET.md)*
