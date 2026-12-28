# jztan/pdf-mcp

⭐ 187 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jztan/pdf-mcp) · [官网](https://pdf-mcp.jztan.com) · 个人维护

**给 AI agent 的 PDF 检索 MCP 服务器：页级证据支撑每个答案**

面向 Claude Code 等 MCP 客户端提供 13 个 PDF 工具：混合检索（BM25 关键词+语义）、按页读取、表格抽取、矢量图表转 (x,y) 数据、Tesseract OCR、多栏与日文竖排阅读顺序，以及整文件夹的预热/分诊/跨文档检索。每个返回片段携带页码出处，隐藏文本（含注入指令）被标记而非直接传递；SQLite 缓存跨重启复用，可选 CUDA 嵌入加速大文件夹预热。提供 .mcpb 桌面扩展、HTTP 远程模式与 Docker 镜像。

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

- 13 个专用工具：检索/读页/渲染/图表抽取/语料库管理
- 混合搜索（BM25+语义）与跨文档两阶段 RRF 检索
- 页级出处与隐藏文本信任标记（content_trust）
- SQLite 缓存跨重启；可选 CUDA 嵌入加速

## 适用场景

- 让 Claude Code/Cursor 等 agent 检索并问答大型 PDF 报告
- 把整个文件夹的 PDF 当作 agent 知识库跨文档搜索
- 处理扫描件、表格和多栏/日文竖排版式文档
- 自建 HTTP 服务供多个客户端共享已预热的语料库

## 场景标签

`RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: The agent decides when to search; pdf-mcp does the retrieval and hands back excerpts, each with the page it came fr
> L111: 13 specialized tools rather than one monolithic one. Typical pattern:

## 星数曲线

```mermaid
xychart-beta
    title "jztan/pdf-mcp 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 174 --> 188
    line [175, 176, 178, 180, 181, 183, 184, 185, 186, 187, 187]
```

2026-11-29 175 → 2026-12-28 187（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8998098c9c49` · [字段定义](../../DATASET.md)*
