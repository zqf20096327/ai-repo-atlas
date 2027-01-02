# EvotecIT/OfficeIMO

⭐ 790 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**给 .NET 开发者的免 Office/COM 文档创建、读取与转换库**

OfficeIMO 是 MIT 许可的 .NET 库族，用于创建、读取、编辑、转换 Word、Excel、PowerPoint、PDF 及 Visio、OneNote、邮件、电子书等 103 种格式，提供 380 条转换路线并返回转换损失报告。引擎为纯托管代码，不依赖 Microsoft Office、COM 或原生依赖，可在 Windows、macOS、Linux、容器与 WebAssembly 中运行。使用方式包括 NuGet 包、PowerShell 模块、CLI 工具（需 .NET 10 SDK）、面向 AI agent 的 MCP server、桌面应用与浏览器工具；读取器可将文档输出为文本、表格、元数据与分块，供索引或 AI 管线使用。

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

- 103 种格式、380 条转换路线，转换返回损失报告，可设 Fail 策略阻止有损写出
- 免 Microsoft Office、免 COM、免原生依赖，支持 NativeAOT 与 WebAssembly
- 读取器输出带来源位置的分块文本，适配搜索索引与 AI 管线
- 同一 CLI 可作为 MCP server 供 AI agent 调用

## 适用场景

- 在 .NET 应用或 CI 中批量生成与转换 Office 文档
- 为搜索或 RAG 管线批量提取文档文本与表格
- 给 AI agent 接入文档读写与转换的 MCP 工具
- 在无 Office 的 Linux 服务器上处理文档格式转换

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L79: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 749 --> 793
    line [752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772, 774, 775, 776, 777, 789, 790, 790]
```

2026-12-03 752 → 2027-01-02 790（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f4325c08a5c7` · [字段定义](../../DATASET.md)*
