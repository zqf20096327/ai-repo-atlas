# EvotecIT/OfficeIMO

⭐ 772 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免费 .NET 库：无需 Office 即可读写转换办公与 PDF 文档**

MIT 许可、不依赖 Microsoft Office 与 COM 的 .NET 文档处理库集合，覆盖 Word/Excel/PowerPoint/PDF/Visio/OneNote/邮件等 102 种格式与 379 条转换路线。使用方式包括 NuGet 包、PowerShell 模块 PSWriteOffice、officeimo 命令行工具、面向 AI agent 的 MCP 服务器、OfficeIMO Studio 桌面应用与浏览器工具。读取器可将文档转为文本/表格/分块供索引或 AI 管线使用，支持转换损失报告、内容安全检查、文档签名与 NativeAOT/WebAssembly 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 102 种格式、379 条转换路线，转换返回损失报告并可设 Fail 策略
- MIT 许可，纯托管代码，无需 Microsoft Office 或 COM，跨 Windows/macOS/Linux
- 可作为 MCP 服务器供 AI agent 调用文档工具
- 读取器输出文本、表格、元数据与带位置的分块，供搜索与 AI 管线使用

## 适用场景

- 在 .NET 应用中生成和转换 Word/Excel/PPT/PDF 文档
- 在服务器或容器中批量转换文档而无需安装 Office
- 为 RAG/搜索索引批量提取文档文本与分块
- 让 AI agent 通过 MCP 调用文档读取、搜索与转换

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L79: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 713 --> 777
    line [718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772]
```

2026-11-19 718 → 2026-12-18 772（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d4e576a77f9d` · [字段定义](../../DATASET.md)*
