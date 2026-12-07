# EvotecIT/OfficeIMO

⭐ 761 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 Office/COM 的 .NET 库，创建读取转换 Office 与 PDF 等文档**

MIT 许可的 .NET 文档处理库套件，覆盖 Word、Excel、PowerPoint、PDF 及 Visio、OneNote、邮件、电子书等 98 种格式与 361 条转换路线，无需 Microsoft Office 或 COM。以按格式拆分的 NuGet 包提供，并提供 PowerShell 模块（PSWriteOffice）、命令行工具（OfficeIMO.Tool）、MCP 服务器供 AI agent 调用、桌面应用 OfficeIMO Studio 与浏览器工具。面向需要在服务、容器、CI 中处理文档的 .NET 开发者。转换返回损失报告，支持 NativeAOT 与 WebAssembly 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 98 种格式、361 条转换路线，各格式独立 NuGet 包按需引用
- 无需 Microsoft Office、COM 或原生依赖，运行于 Windows/macOS/Linux
- 读取文档为文本/表格/分块供搜索与 AI 管线使用，含可选 OCR 提供者
- MCP 服务器与 Document Tools 插件接入 Claude Code、Codex、VS Code、Cursor

## 适用场景

- 在服务或 CI 中生成和转换 Word/Excel/PPT/PDF 文档
- 批量读取文档为分块文本用于搜索索引或 AI 管线
- 清理文档中的隐藏信息并为 Word/PDF/邮件签名
- 让 AI agent 通过 MCP 服务器执行文档转换与检索

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 621 --> 773
    line [633, 666, 683, 686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761]
```

2026-11-07 633 → 2026-12-07 761（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5d53ae8a1065` · [字段定义](../../DATASET.md)*
