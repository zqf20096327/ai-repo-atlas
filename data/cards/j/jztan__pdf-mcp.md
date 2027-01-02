# jztan/pdf-mcp

⭐ 189 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jztan/pdf-mcp) · [官网](https://pdf-mcp.jztan.com) · 个人维护 · 中文 README

**给 AI agent 提供 PDF 检索的 MCP 服务器：带页级出处**

一个面向 MCP 客户端的 PDF 检索服务器：提供 13 个工具，覆盖混合检索（BM25+语义）、按页读取、表格与图表数据抽取、OCR、多栏与日文竖排阅读顺序修正，以及整文件夹的预热、分诊与跨文档检索。每条摘录附带来源页码，隐藏文本（含注入指令）被标记为不可信。支持 Claude Desktop 扩展包安装、uv/pipx 安装，另提供 HTTP 传输与 GHCR Docker 镜像。检索用 SQLite 缓存，CUDA 嵌入为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个专用工具：检索、按页读取、表格、图表 (x,y) 抽取、渲染、语料库操作
- 混合检索（BM25+语义）与整文件夹预热/分诊/跨文档搜索，SQLite 缓存跨重启
- 页级出处与隐藏文本（含注入指令）不可信标记
- 矢量图表输出精确 (x, y) 数据，OCR 经 Tesseract 并行处理

## 适用场景

- 让 Claude Code 或其他 MCP 客户端查询大 PDF 或整个 PDF 文件夹
- 读取扫描件、多栏排版和日文竖排文档并核对原文
- 把本地 PDF 文件夹当作 agent 知识库做跨文档检索
- 在 token 预算受限时只读取相关页面并核验答案出处

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: The agent decides when to search; pdf-mcp does the retrieval and hands back excerpts, each with the page it came fr
> L111: 13 specialized tools rather than one monolithic one. Typical pattern:
> L83: For VS Code, Cursor, Codex CLI, Kiro or any other MCP client, see

## 星数曲线

```mermaid
xychart-beta
    title "jztan/pdf-mcp 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 177 --> 189
    line [178, 180, 181, 183, 184, 185, 186, 187, 188, 188]
```

2026-12-04 178 → 2027-01-02 188（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `32cdefff1482` · [字段定义](../../DATASET.md)*
