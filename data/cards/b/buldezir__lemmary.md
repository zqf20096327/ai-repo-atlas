# buldezir/lemmary

⭐ 128 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/buldezir/lemmary) · [官网](https://lemmary.app) · 个人维护

**自托管文档库：扫描件/PDF/办公文件入库、OCR、AI 检索研究**

Go + PocketBase 后端、React 前端的自托管文档管理系统。支持上传 PDF/图片/Word/Excel 等文件、网络扫描仪直扫、监控文件夹与 IMAP 附件摄取、从 Paperless-ngx 迁移；通过可配置的 OCR 引擎提取文本，用 OpenAI 兼容 AI 提供方抽取标题/日期/标签/摘要；提供全文检索（Bleve/BM25）、AI 辅助搜索与 Deep Research（引用出处的长文回答）两个页面；支持全库备份恢复、静态加密与 Passkey 登录。兼容 paperless-ngx REST API（部分覆盖），Docker 部署，源码为 source-available 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种摄取通道：扫描仪直扫（eSCL/AirScan）、监控文件夹、IMAP 附件、zip 导入、Paperless-ngx 迁移
- 可配置 OCR 引擎：Mistral/Google Vision/Tesseract/OCRIA-nano/docling-serve 等七种
- AI 抽取元数据 + 两个检索页面：AI 辅助搜索与带引用的 Deep Research
- 全库备份恢复、静态加密、Passkey 登录、兼容 paperless-ngx API

## 适用场景

- 把家庭或团队纸质扫描件与 PDF 整理成可搜索的档案库
- 从扫描仪和邮箱自动收文件，AI 补齐标题、日期、标签后人工复核入库
- 用自然语言在档案里提问，拿到带出处链接的研究式回答

## 场景标签

`RAG` `OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Document storage built with Go + PocketBase and a React + TanStack Router frontend. Upload documents, run OCR, extra
> L23: - AI metadata extraction: title, date, type, tags, summary
> L25: - Two search pages, one per path: **AI assisted search** (`/rag/search`) finds documents and lists them as cards; *

## 星数曲线

```mermaid
xychart-beta
    title "buldezir/lemmary 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-17"]
    y-axis "stars" 114 --> 129
    line [115, 117, 119, 120, 121, 122, 123, 125, 126, 128, 128]
```

2026-11-10 115 → 2026-12-17 128（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5630e97eff38` · [字段定义](../../DATASET.md)*
