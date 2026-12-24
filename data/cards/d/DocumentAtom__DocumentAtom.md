# DocumentAtom/DocumentAtom

⭐ 56 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DocumentAtom/DocumentAtom) · 组织维护

**把各类文档拆解为结构化原子片段的解析与分块库**

以 .NET 包与多语言 SDK 提供的文档解析库：将 CSV、JSON、XML、HTML、Markdown、Word、Excel、PowerPoint、PDF、RTF、EPUB、OpenDocument、邮件及图片等输入拆解为原子片段，并支持 11 种服务端分块策略、每请求级解析设置与文档元数据读取。嵌入图片的文本提取依赖宿主机安装 Tesseract v5。提供 REST 服务、MCP server、可观测性接口及面向 RAG 的 DataIngestion 集成包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CSV/JSON/XML/HTML/Markdown/Office/PDF/EPUB/邮件/图片等多格式提取
- 服务端 11 种分块策略，返回可直接嵌入的 Chunks
- JSON envelope 提供每请求解析、分块与 OCR 设置
- 提供 REST server、MCP server 与 TypeScript/Python/C# SDK

## 适用场景

- 为 RAG 流水线准备文档解析与分块
- 批量提取 Office/PDF/邮件中的正文、表格、批注与附件
- 读取文档标题、作者、日期等元数据

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: DocumentAtom provides a light, fast library for breaking input documents into constituent parts (atoms), useful for 
> L15: |`DocumentAtom.DataIngestion`|Microsoft.Extensions.AI integration for RAG|NuGet Version|
> L207: v3.0 introduces server-side chunking with 11 strategies. When enabled, each `Atom` in the response includes a `Chu

## 星数曲线

```mermaid
xychart-beta
    title "DocumentAtom/DocumentAtom 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-22", "2026-12-24"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-25 54 → 2026-12-24 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `16d8db9c4e5d` · [字段定义](../../DATASET.md)*
