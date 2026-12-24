# jztan/pdf-mcp

⭐ 185 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jztan/pdf-mcp) · [官网](https://pdf-mcp.jztan.com) · 个人维护 · 中文 README

**给 AI agent 用的 PDF 检索 MCP 服务器：页级证据核验答案**

pdf-mcp 是一个 MCP 服务器，让 Claude Code 等客户端 agent 搜索单个 PDF 或整个文件夹：agent 决定何时搜索，pdf-mcp 负责检索并返回带页码出处的摘录；混合检索（BM25 关键词+语义）、选择性读页、表格结构化输出、向量图表 (x,y) 数据抽取、Tesseract OCR、多栏与日文竖排阅读顺序。隐藏文本（含注入指令）被标记为不可信而非静默传递。提供 13 个工具、SQLite 跨重启缓存、GHCR Docker 镜像与 HTTP 传输，CUDA 嵌入为可选加速。需 Python 3.11–3.14；OCR 需另装 Tesseract。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个专用工具：pdf_info/pdf_search/pdf_read_pages/pdf_corpus_search 等
- 混合检索（BM25+语义）与带页码出处的段落摘录
- 隐藏文本与注入指令按不可信内容逐页标记
- 多栏与日文竖排阅读顺序还原，扫描页并行 OCR

## 适用场景

- 让 Claude Code 等 agent 检索并总结大型 PDF，只读相关页以节省 token
- 对扫描件、多栏学术论文或日文竖排文档提问并核对页级证据
- 把整个 PDF 文件夹预热后作为 agent 知识库跨文档搜索

## 场景标签

`RAG` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: The agent decides when to search; pdf-mcp does the retrieval and hands back excerpts, each with the page it came fr
> L111: 13 specialized tools rather than one monolithic one. Typical pattern:
> L163: STDIO is the default and is what every example above uses. `pdf-mcp-http`

## 星数曲线

```mermaid
xychart-beta
    title "jztan/pdf-mcp 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 173 --> 186
    line [174, 175, 176, 178, 180, 181, 183, 184, 185, 185]
```

2026-11-25 174 → 2026-12-24 185（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `22f3759ab3fe` · [字段定义](../../DATASET.md)*
