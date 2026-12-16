# EvotecIT/OfficeIMO

⭐ 771 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**无需 Office/COM 的 .NET 文档库：创建、读取、转换 Office/PDF 等百余种格式**

一组 MIT 许可、托管代码实现的 .NET 库，覆盖 101 种格式与 371 条转换路由，包括 Word/Excel/PowerPoint/PDF 的创建、读取、编辑、转换，以及 Visio、OneNote、Email、电子书、BibTeX 等；转换返回损失报告并支持 FailOnLoss。可按格式引用独立 NuGet 包，另提供 PowerShell 模块、CLI 工具、MCP server（供 AI agent 调用）、桌面应用与浏览器工具。无需 Microsoft Office 或 COM，支持 NativeAOT 与 WebAssembly。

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

- 101 种格式、371 条转换路由，按格式拆分为独立 NuGet 包
- 转换返回损失报告，可设 FailOnLoss 阻止有损写出
- 提供 MCP server 与 Document Tools 插件供 AI agent 调用
- 无 Office/COM/原生依赖，支持 Windows/macOS/Linux、NativeAOT 与 WebAssembly

## 适用场景

- 在 .NET 应用中生成或转换 Word/Excel/PPT/PDF 文档
- 在 CI 或脚本中用 PowerShell/CLI 批量转换文件夹
- 把文档读取成文本、表格与分块供搜索或 AI 管道索引
- 在浏览器中本地转换与整理文件，无需上传

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 708 --> 776
    line [713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771]
```

2026-11-17 713 → 2026-12-16 771（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c53df1407f25` · [字段定义](../../DATASET.md)*
