# EvotecIT/OfficeIMO

⭐ 767 · C# · MIT · 推送 2026-12-10 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**无需 Office/COM 的 .NET 文档处理库，供开发者创建转换 Office/PDF 等文件**

MIT 许可的 .NET 库家族，用于创建、读取、编辑、转换 Office、PDF、电子邮件、OneNote 等格式，声明支持 98 种格式与 361 条转换路由，转换返回损失报告。不依赖 Microsoft Office 或 COM，运行于 Windows/macOS/Linux。提供 NuGet 包、PowerShell 模块、CLI、MCP server（供 AI agent 调用）、桌面应用与浏览器工具多种使用方式；文档读取器输出文本/表格/分块供索引或 AI 管线使用，可选 OCR。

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

- 98 种格式、361 条转换路由，转换结果附损失报告（FailOnLoss 可选）
- 托管代码实现，无需 Microsoft Office、COM 或原生依赖
- 同一工具可作 MCP server 暴露给 AI agent，并提供文档读取与分块接口
- core 引擎支持 NativeAOT，浏览器工具以 WebAssembly 运行

## 适用场景

- 在 .NET 应用中生成 Word/Excel/PowerPoint 报告并另存为 PDF
- 批量转换文件夹内多种文档格式并获得损失报告
- 读取文档为文本与分块，供索引或 AI 管线使用
- 清理文档中的作者、批注等隐藏信息并签名

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L78: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 23 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 678 --> 775
    line [686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767]
```

2026-11-11 686 → 2026-12-10 767（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `602dfa54c5c3` · [字段定义](../../DATASET.md)*
