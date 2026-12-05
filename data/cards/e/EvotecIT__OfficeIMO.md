# EvotecIT/OfficeIMO

⭐ 758 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 COM 的 .NET Office 文档处理库，供开发者生成、读取、转换多格式文档**

一组 MIT 许可、无需 Microsoft Office 与 COM 的 .NET 托管代码库，覆盖 Word/Excel/PowerPoint/PDF 等 98 种格式与 361 条转换路由，可创建、读取、编辑、转换文档。提供 NuGet 分格式包、PowerShell 模块 PSWriteOffice、officeimo CLI、桌面应用 Studio 与浏览器工具。转换返回损失报告并支持 FailOnLoss；读取器输出带来源位置的文本/表格/分块，供检索与 AI 管线索引；还可清除隐藏元数据、签名文档。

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

- 98 种格式、361 条转换路由，转换结果附损失报告
- 无需 Office/COM，托管代码运行于 Windows/macOS/Linux、容器与构建代理
- OfficeDocumentReader 将文档读为带来源位置的文本/表格/分块
- officeimo 可作为 MCP server 暴露读取、搜索与转换给 agent

## 适用场景

- 在 .NET 应用中生成 Word 报告、Excel 表格与 PowerPoint 幻灯片并另存 PDF
- 批量转换文件夹中的文档并检查转换损失
- 为检索或 AI 管线把各格式文档抽取为带位置的文本块
- 在终端或 CI 任务中用 CLI 处理文档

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
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 621 --> 770
    line [648, 633, 666, 683, 686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752, 756, 758]
```

2026-11-02 648 → 2026-12-05 758（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dd47da05ba8c` · [字段定义](../../DATASET.md)*
