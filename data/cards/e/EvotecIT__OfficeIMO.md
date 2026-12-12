# EvotecIT/OfficeIMO

⭐ 768 · C# · MIT · 推送 2026-12-12 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 Office/COM 的 .NET 文档库：创建、读取、编辑、转换 Office/PDF/邮件等 98 种格式**

一组 MIT 许可、纯托管代码的 .NET 库，覆盖 Word、Excel、PowerPoint、PDF、Visio、Project、OneNote、邮件、电子书等 98 种格式与 362 条转换路由，不需要安装 Microsoft Office 或 COM。除 NuGet 库外，提供 PowerShell 模块 PSWriteOffice、officeimo 命令行（dotnet tool）、面向 AI agent 的 MCP 服务器、Windows/Linux 桌面应用 OfficeIMO Studio 以及运行于 WebAssembly 的浏览器工具。转换会返回目标格式无法承载内容的报告，可设 FailOnLoss 中止有损写出；读取器可输出带来源位置的文本、表格与分块供索引或 AI 管道使用。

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

- 98 种格式、362 条转换路由，按格式拆分为独立 NuGet 包
- 无需 Microsoft Office/COM/原生依赖，支持 NativeAOT 与 WebAssembly
- SaveAs/To 转换返回损失报告，可设 FailOnLoss 阻止有损写出
- officeimo mcp serve --stdio 将读取、搜索、转换暴露给 AI agent

## 适用场景

- 在 .NET 服务或容器中生成与转换 Word/Excel/PPT/PDF 文档
- 在 CI 中用命令行批量转换文档并保留转换损失报告
- 把多种文档读成带来源位置的分块用于索引或 AI 管道
- 清除文档中的作者、批注、隐藏文本等敏感信息

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L78: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 684 --> 775
    line [691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768]
```

2026-11-13 691 → 2026-12-12 768（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `96f6670ad74f` · [字段定义](../../DATASET.md)*
