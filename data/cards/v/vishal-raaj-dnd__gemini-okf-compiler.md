# vishal-raaj-dnd/gemini-okf-compiler

⭐ 14 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/vishal-raaj-dnd/gemini-okf-compiler) · 个人维护

**为 RAG 开发者把文档编译成结构化知识图谱的工具**

OmniOKF 是一个 Python CLI 工具，将 PDF、DOCX、XLSX、PPTX、HTML、Markdown 文档编译为 OKF bundle：由带 YAML 元数据、相对交叉链接和主索引的 Markdown 文件目录组成，供 AI agent 按需遍历而非整篇注入上下文。PDF 标题经 PyMuPDF 按字号比例推断；元数据提取默认调用 Gemini（gemini-2.0-flash），未设 API key 时可用 --offline 离线启发式模式。交叉链接基于 TF-IDF 生成，支持 MD5 增量缓存、过期文件清理与 GitHub Action 自动编译。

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

- 支持 .pdf/.docx/.xlsx/.pptx/.html/.md 六种格式原生解析
- --offline 离线启发式模式可在零 API 调用下完成编译
- TF-IDF 自动生成概念间相对交叉链接与 Mermaid 知识图谱
- MD5 哈希增量缓存，未变更文件可跳过重编译

## 适用场景

- 把散落的内部文档整理成 agent 可导航的知识库
- 构建 RAG 管道前预处理与切分文档
- 在无 API key 的离线环境中批量结构化文档

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11:  Turn messy PDFs, Word docs, spreadsheets, and HTML pages into clean, cross-linked
> L24: OmniOKF compiles your documents into an **OKF bundle** — a directory of small, categorized Markdown files with YAML
> L33: An AI agent reads `index.md`, picks the 2-3 concept files it needs, follows cross-links to related topics, and answ

## 星数曲线

```mermaid
xychart-beta
    title "vishal-raaj-dnd/gemini-okf-compiler 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `10e45cceeba3` · [字段定义](../../DATASET.md)*
