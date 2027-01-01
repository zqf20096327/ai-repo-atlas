# sandraschi/calibremcp

⭐ 56 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sandraschi/calibremcp) · 个人维护

**通过 MCP 将 Calibre 电子书库接入 AI 助手进行管理**

基于 FastMCP 3.2 的 MCP 服务器，直接读取 Calibre 的 metadata.db，提供 34 个聚合工具，支持自然语言的图书库管理：元数据语义检索（LanceDB RAG）、FTS5 与向量嵌入的混合检索（RRF 融合）、全文分块检索、OPDS 目录发现与去重、藏书缺口分析等。附带 Next.js 15 WebApp（AI 图书管理员对话，可配 Ollama/LM Studio/OpenAI）与 Tauri Windows 桌面安装包；Claude Desktop 可通过 .mcpb 包安装，WebApp 默认仅回环访问且无认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个 MCP 聚合工具，stdio + HTTP 双通道连接
- LanceDB 元数据语义检索与 FTS5+RRF 混合检索
- OPDS 1.2/2.0 目录浏览、查重与导入
- Windows 安装包、Claude Desktop .mcpb、源码三种安装方式

## 适用场景

- 用自然语言查询和管理 Calibre 电子书库
- 对藏书做语义搜索与智能书架整理
- 通过 OPDS 目录发现并导入图书

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L28: calibre-mcp bridges your Calibre e-book library and AI assistants (Claude Desktop, Cursor, etc.) via the Model Cont
> L86: - **FastMCP 3.2** — Universal connect (stdio + HTTP), sampling, agentic tool chaining

## 星数曲线

```mermaid
xychart-beta
    title "sandraschi/calibremcp 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 54, 55, 56, 56]
```

2026-12-02 52 → 2027-01-01 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3651156a60f7` · [字段定义](../../DATASET.md)*
