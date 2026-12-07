# jztan/pdf-mcp

⭐ 178 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jztan/pdf-mcp) · [官网](https://pdf-mcp.jztan.com) · 个人维护

**面向 AI agent 的 PDF 检索 MCP 服务器：带页级证据的问答检索**

一个 MCP 服务器，让 Claude Code 等 AI agent 对单个 PDF 或整个文件夹执行 agentic RAG：混合检索（BM25 关键词+语义）、按需读取特定页、抽取表格与图表 (x,y) 数据、Tesseract OCR 扫描页，并处理多栏与日文竖排阅读顺序。每次返回摘录均附带页码来源；隐藏文本（含注入指令）被标记为不可信；SQLite 缓存跨重启复用；可选 CUDA 嵌入加速大文件夹预热。提供 Claude Desktop 扩展包、uv/pipx 安装、Python 函数调用与 HTTP/Docker 部署方式。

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

- 13 个专用工具：检索、按页读取、渲染、图表抽取、语料库三检与缓存管理
- 混合检索（BM25+语义）返回带页码出处的段落摘录
- 隐藏文本与注入指令标记为不可信，不做静默传递
- 支持多栏、日文竖排等 CJK 版式的正确阅读顺序与 OCR

## 适用场景

- 让 agent 检索并总结大 PDF（如年报、论文），只读相关页省 token
- 把一个 PDF 文件夹当作 agent 知识库做跨文档搜索
- 对扫描件进行 OCR 并核对提取文本与页面实际内容
- 以页级证据核验 agent 回答的出处

## 场景标签

`RAG` `文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: The agent decides when to search; pdf-mcp does the retrieval and hands back excerpts, each with the page it came fr
> L63: ### Claude Code and other MCP clients
> L111: 13 specialized tools rather than one monolithic one. Typical pattern:

## 星数曲线

```mermaid
xychart-beta
    title "jztan/pdf-mcp 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 153 --> 180
    line [155, 168, 170, 171, 172, 173, 174, 175, 176, 178, 178]
```

2026-11-07 155 → 2026-12-07 178（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3c794a522dff` · [字段定义](../../DATASET.md)*
