# ZakeryZhu/Agent-for-Research

⭐ 84 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ZakeryZhu/Agent-for-Research) · 个人维护 · 中文 README

**给 Zotero 用户的文献研究助手插件：读 PDF、OCR、检索与溯源引用**

面向 Windows x64 与 macOS Apple Silicon 的 Zotero 插件（.xpi 安装），附带可选 Chrome/Edge 浏览器扩展与本地运行时。用户可对单个或多篇论文提问、跨集合比较方法与局限、按关键词或嵌入检索已同步的文献库；对扫描版 PDF 提供本地 RapidOCR 或云端 MinerU 识别；回答带页码级引用，可跳回 PDF 原文核对。模型侧支持直连 Codex/Claude Code/Antigravity/DeepSeek Harness 客户端或填 API key 的模型服务；文本抽取、索引与本地 OCR 在本地运行。安装运行时约需 2 GB 空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答带引用，可跳转到 PDF 页面核对原文
- 本地 RapidOCR 或云端 MinerU 处理扫描版 PDF
- 支持多篇论文跨集合比较与关键词/嵌入检索文献库
- 通过 MCP 以只读工具接入 CLI 客户端

## 适用场景

- 边读论文边提问并核对引用出处
- 跨多篇论文比较实验方法与 GPU 内存占用
- 在已同步的 Zotero 文献库中查找段落与页码
- 检索 CNKI/Web of Science 等需登录数据库并结合全文提问

## 场景标签

`RAG` `科研工具` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3:  Search and compare papers in Zotero. Follow citations back to the source.
> L35:  Ask about a passage or figure and follow a citation back to the PDF page.
> L164:  Zotero PDFs feed a local index with optional OCR. The research agent combines relevant passages with optional web

## 星数曲线

```mermaid
xychart-beta
    title "ZakeryZhu/Agent-for-Research 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 74 --> 85
    line [75, 84]
```

2026-12-23 75 → 2026-12-24 84（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `471a4eeda3ae` · [字段定义](../../DATASET.md)*
