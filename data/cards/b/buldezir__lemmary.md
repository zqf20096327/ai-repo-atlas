# buldezir/lemmary

⭐ 130 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/buldezir/lemmary) · [官网](https://lemmary.app) · 个人维护

**自托管文档库：OCR、元数据提取与自然语言检索研究**

Go + PocketBase 后端、React 前端的自托管文档管理系统。上传 PDF、图片、Office 文件或从网络扫描仪/IMAP 邮箱/监视文件夹摄取，运行 OCR 并用 OpenAI 兼容的 AI 提供商提取标题、日期、标签、摘要，提供全文检索、AI 辅助搜索与 Deep Research（阅读数百份文档并生成带引用的回答）。实现 paperless-ngx 兼容 REST API，可接入第三方客户端；支持全库备份恢复与静态加密。运行需配置 OCR 与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- paperless-ngx 兼容 REST API，支持 swift-paperless 等第三方客户端接入
- 多种 OCR 后端：Mistral Document OCR、Google Cloud Vision、内置 Tesseract/OCRia-nano、自托管 docling-serve
- AI 辅助搜索与 Deep Research：tool-calling agent 混合检索（关键词+嵌入）并生成带引用回答
- 可选静态加密与整库 zip 备份恢复

## 适用场景

- 将扫描件和 PDF 整理为可全文检索的文档库
- 用自然语言向文档档案提问并获得带来源引用的回答
- 从 Paperless-ngx/Papra 迁移现有文档库
- 通过监视文件夹或 IMAP 邮箱自动摄取文档

## 场景标签

`RAG` `OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Document storage built with Go + PocketBase and a React + TanStack Router frontend. Upload documents, run OCR, extra
> L25: - Two search pages, one per path: **AI assisted search** (`/rag/search`) finds documents and lists them as cards; *

## 星数曲线

```mermaid
xychart-beta
    title "buldezir/lemmary 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 119 --> 131
    line [120, 121, 122, 123, 125, 126, 128, 129, 128, 129, 130]
```

2026-11-17 120 → 2026-12-24 130（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e041ccfbebd` · [字段定义](../../DATASET.md)*
