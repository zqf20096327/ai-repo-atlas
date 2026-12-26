# EvotecIT/OfficeIMO

⭐ 776 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**无需 Office/COM 的 .NET 文档处理库：创建读取编辑转换多格式**

MIT 许可的托管代码 .NET 库族，用于创建、读取、编辑、转换 Word、Excel、PowerPoint、PDF 及 Visio、OneNote、邮件、电子书、Markdown 等 102 种格式，提供 379 条转换路线并在有损转换时返回报告。按格式拆分为独立 NuGet 包，同一引擎可通过 .NET、PowerShell 模块、CLI（dotnet tool）、MCP server（供 AI agent 调用）、桌面应用和浏览器 WebAssembly 使用。不需 Microsoft Office、COM 或原生依赖，支持 NativeAOT，读取器可为搜索和 AI 管线输出文本、表格、元数据与分块，并支持隐藏内容检测与元数据清除。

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

- 102 种格式、379 条转换路线，每条路线返回转换损失报告
- 无 Microsoft Office/COM/原生依赖，托管代码跨 Windows/macOS/Linux 运行
- 同一引擎提供 NuGet 包、PowerShell 模块、CLI、MCP server、桌面与浏览器形态
- OfficeDocumentReader 输出文本/表格/分块供索引或 AI 管线使用

## 适用场景

- 在 .NET 应用中批量生成与转换 Office 文档
- 在 CI 任务中用 CLI 做文档格式转换
- 为搜索或 RAG 管线提取文档内容与分块
- 让 AI agent 通过 MCP server 读写转换文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L79: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 740 --> 778
    line [743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772, 774, 775, 775]
```

2026-11-27 743 → 2026-12-26 775（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d3e1d585e653` · [字段定义](../../DATASET.md)*
