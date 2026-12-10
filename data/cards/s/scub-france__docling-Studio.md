# scub-france/docling-Studio

⭐ 283 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/scub-france/docling-Studio) · [官网](https://pier-jean-docling-studio.hf.space/) · 组织维护

**给 AI agent 提供 PDF 精确检索与引用的 MCP 文档服务**

基于 Docling 的 PDF 解析与可视化工具：导入 PDF 后在页面上标注每个标题、段落、表格与图片的位置框，用户可核对并修正提取结果，导出 Markdown 或 Docling JSON。同时提供 MCP 服务，让 Claude、Cursor 等 MCP 客户端在 token 预算内按节读取文档，并引用经服务端核验的原文段落，无分块、无嵌入、无向量库。经 Docker 镜像分发，本地运行无需 GPU。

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

- 运行 Docling 解析 PDF，逐元素绘制页面位置框
- MCP 服务让 agent 按 token 预算读取文档并引用核验段落
- 无需分块、嵌入或向量库
- 支持本地 Ollama 模型回答问题并展示推理步骤

## 适用场景

- 让 Claude 或 Cursor 直接读取并引用本地 PDF 文档
- 核对与修正 Docling 的 PDF 提取结果
- 把解析后的文档导出为 Markdown 或 JSON

## 场景标签

`文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L32: - Lets AI agents read and cite your documents over MCP (on by default, no authentication: keep port 3000 private; s
> L42: |MCP server|Letting agents read and cite your documents|

## 星数曲线

```mermaid
xychart-beta
    title "scub-france/docling-Studio 星数(近 11 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-09", "2026-12-10"]
    y-axis "stars" 270 --> 285
    line [271, 272, 273, 277, 278, 280, 281, 283, 284, 283, 283]
```

2026-11-11 271 → 2026-12-10 283（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `37fb89ec9662` · [字段定义](../../DATASET.md)*
