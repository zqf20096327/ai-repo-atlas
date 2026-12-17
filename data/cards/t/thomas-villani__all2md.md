# thomas-villani/all2md

⭐ 33 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/thomas-villani/all2md) · [官网](https://all2md.readthedocs.io/) · 个人维护

**把 40+ 格式文档转 Markdown，供 LLM/RAG 流水线使用**

all2md 提供 PDF、Office 文件、电子书、邮件等 40+ 格式与 Markdown 的双向转换，核心是 MIT 许可的本地 Python 工具。使用方式包括 CLI（rcat/all2md 命令）、Python API（to_markdown/convert/chunk）以及内置 MCP 服务器。面向需要在 RAG 流水线中解析文档的开发者：chunk 命令一步转换并切分、携带章节标题与页码；report 命令输出转换质量评分；另有 GitHub Action 把往返保真度作为 CI 质量门。转换器依赖按格式以 extras 形式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 输入格式转 Markdown，Markdown 可回转 DOCX/PDF/PPTX/HTML/EPUB 等
- all2md chunk 一步转换切分，输出带章节标题与页码的 JSONL
- 内置 MCP 服务器，提供文档读取/搜索/写入等 7 个工具
- report 命令输出无参考质量卡，GitHub Action 可设保真度阈值门禁

## 适用场景

- 为 RAG 流水线批量把文档转成 Markdown 并切分成 chunk
- 在终端直接阅读 PDF/Word/PPT 文件，无需浏览器或 Office
- 让 Claude 等助手通过 MCP 读取本地文档并生成 Word 文件
- 在 CI 中检测文档转换质量的回归

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Read, convert, search, and chunk PDFs, Office files, e-books, emails, and 40+ other formats, as Markdown and back 
> L156: all2md ships a Model Context Protocol server, so an assistant like Claude can read your PDFs and Office files, wri

## 星数曲线

```mermaid
xychart-beta
    title "thomas-villani/all2md 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-16", "2026-12-17"]
    y-axis "stars" 32 --> 36
    line [35, 34, 33, 33]
```

2026-11-18 35 → 2026-12-17 33（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2102115b364b` · [字段定义](../../DATASET.md)*
