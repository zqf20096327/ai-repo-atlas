# EvotecIT/OfficeIMO

⭐ 750 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**给 .NET 开发者的免 COM/免 Office 文档读写转换库**

一组 MIT 许可的 .NET 托管代码库，用于创建、读取、编辑、转换 Word/Excel/PowerPoint/PDF 等 96 种格式、349 条转换路线，不依赖 Microsoft Office 与 COM，可在 Windows/macOS/Linux 的应用、容器、CI 中运行。提供按格式拆分的 NuGet 包、PowerShell 模块、CLI 工具、MCP server（供 AI agent 调用）与桌面应用 Studio；转换返回损失报告（可设 FailOnLoss），读取器可输出带来源位置的文本/表格/分块用于索引或 AI 管线，OCR 为可选 provider。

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

- 96 种格式、349 条转换路线，转换返回损失报告并支持 FailOnLoss
- 无需 Microsoft Office 与 COM，支持 NativeAOT 与 WebAssembly（浏览器工具）
- 以 MCP server 形式向 AI agent 暴露读取、搜索与转换能力
- 读取器输出带来源位置的 chunk，供搜索与 AI 管线索引

## 适用场景

- .NET 应用中生成带主题样式的 Word/Excel/PPT 报告
- 批量转换文档文件夹并获得逐路由的兼容性报告
- 为文档建立搜索索引或接入 AI 文档处理管线
- 在 PowerShell 脚本或 CI 中自动化 Office 文件操作

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L78: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 622 --> 761
    line [643, 644, 645, 647, 648, 633, 666, 683, 686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 750]
```

2026-10-28 643 → 2026-11-30 750（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0e5eebfdd992` · [字段定义](../../DATASET.md)*
