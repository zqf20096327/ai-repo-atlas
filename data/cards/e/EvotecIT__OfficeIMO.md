# EvotecIT/OfficeIMO

⭐ 769 · C# · MIT · 推送 2026-12-13 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**给 .NET 开发者的免 COM Office/PDF 等文档创建读取转换库**

OfficeIMO 是一组 MIT 许可的纯托管 .NET 库，支持创建、读取、编辑、转换 Word、Excel、PowerPoint、PDF、Visio、OneNote、电子邮件等约 100 种格式（364 条转换路线），无需安装 Microsoft Office 或 COM 组件。同一引擎可用作 NuGet 包、PowerShell 模块 PSWriteOffice、officeimo 命令行工具、面向 AI 代理的 MCP 服务器、Windows/Linux 桌面应用 OfficeIMO Studio 及运行于 WebAssembly 的浏览器工具。转换返回损失报告，可设置 FailOnLoss 阻止有损写出；读取器输出带来源位置的文本/表格/分块供索引或 AI 管道使用。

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

- 约 100 种格式、364 条转换路线，按格式拆分为独立 NuGet 包
- 无需 Microsoft Office、COM 或本地依赖，支持 NativeAOT 与 WebAssembly
- 转换返回损失报告，FailOnLoss 可阻止有损输出
- officeimo MCP server 与 OfficeDocumentReader 面向代理与检索管道

## 适用场景

- 在 .NET 服务或 CI 中批量生成与转换 Word/Excel/PDF 文档
- 在容器或构建代理中处理 Office 文件而不安装 Office
- 把文档读取为分块文本供索引或 AI 管道使用
- 通过 MCP 服务器让 AI 代理读写与转换文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L79: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 700 --> 775
    line [706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769]
```

2026-11-15 706 → 2026-12-14 769（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `e225b6fedc59` · [字段定义](../../DATASET.md)*
