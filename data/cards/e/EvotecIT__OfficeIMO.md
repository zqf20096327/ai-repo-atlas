# EvotecIT/OfficeIMO

⭐ 772 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 COM 的 .NET Office/PDF/邮件文档读写转换库**

一组 MIT 许可的 .NET 托管代码库，支持创建、读取、编辑、转换 Word、Excel、PowerPoint、PDF、Visio、OneNote、邮件、电子书等 101 种格式（371 条转换路由），不依赖 Microsoft Office 或 COM，可运行于 Windows/macOS/Linux、容器与浏览器（WebAssembly）。除 NuGet 库外，还提供 PowerShell 模块、CLI 工具、桌面应用 OfficeIMO Studio，并可作为 MCP 服务器供 AI agent 调用。转换会返回丢失内容的报告，可选 LossPolicy 在有损转换时中止；面向 AI 管线提供文档读取器与内容安全检查。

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

- 101 种格式、371 条转换路由，转换返回丢失内容报告并可配置有损中止
- 无 Office/COM/原生依赖，支持 NativeAOT 与 WebAssembly
- 提供 MCP 服务器（officeimo mcp serve）供 AI agent 调用文档工具
- OfficeDocumentReader 输出文本/表格/元数据/分块，供索引或 AI 管线使用

## 适用场景

- 在 .NET 应用中生成与转换 Word/Excel/PPT/PDF 文档
- 批量提取文档内容用于搜索索引或 AI 管线
- 为 AI agent 提供文档读写与转换的 MCP 工具
- 在 CI 或容器中做无 Office 依赖的文档自动化

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L113: Every library targets `netstandard2.0` and `net10.0`; Windows builds also target `net472`, so .NET Framework appli

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 709 --> 776
    line [714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770]
```

2026-11-18 714 → 2026-12-17 770（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ecb1a5dc4cef` · [字段定义](../../DATASET.md)*
