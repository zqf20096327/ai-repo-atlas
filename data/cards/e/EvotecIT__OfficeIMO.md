# EvotecIT/OfficeIMO

⭐ 775 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 COM 的 .NET Office/PDF 文档创建、读取、转换库，供开发者与 AI agent 调用**

一组 MIT 许可、纯托管代码的 .NET 库，用于创建、读取、编辑、转换和提取 Word、Excel、PowerPoint、PDF、Visio、OneNote、电子邮件、电子书等 102 种格式，含 379 条转换路由并输出转换损失报告。不依赖 Microsoft Office、COM 或原生依赖，可在 Windows/macOS/Linux 的应用、服务、容器中运行。提供 NuGet 包、PowerShell 模块（PSWriteOffice）、CLI 工具、MCP server、桌面应用（Windows/Linux）与浏览器端工具。文档读取器可将文件解析为文本、表格、元数据与分块，供索引或 AI 流水线使用；OCR 为可选 provider。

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

- 102 种格式、379 条转换路由，转换报告说明目标格式无法承载的内容
- 无需 Microsoft Office、COM 或原生依赖，支持 NativeAOT 与 WebAssembly
- OfficeDocumentReader 输出带来源位置的文本/表格/分块，供检索与 AI 管线使用
- 以 MCP server 形式向 Claude Code、Codex、VS Code、Cursor 暴露读取、搜索与转换

## 适用场景

- 在 .NET 应用中生成带主题样式的 Word/Excel/PowerPoint 报告并另存为 PDF
- 批量转换文件夹中的文档并检查转换损失
- 为检索或 AI 流水线把各类文档解析为分块文本
- 通过 MCP 让编码代理调用文档读取与转换能力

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 720 --> 780
    line [725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772, 774, 775]
```

2026-11-25 725 → 2026-12-24 775（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d05386f42156` · [字段定义](../../DATASET.md)*
