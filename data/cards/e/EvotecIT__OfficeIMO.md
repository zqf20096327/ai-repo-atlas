# EvotecIT/OfficeIMO

⭐ 752 · C# · MIT · 推送 2026-12-01 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**给 .NET 开发者的免 Office/免 COM 文档创建转换库**

MIT 许可的托管代码 .NET 库族，用于创建、读取、编辑、转换 Office、PDF、邮件、OneNote、电子书等 96 种格式（349 条转换路由），无需安装 Microsoft Office 或 COM，可运行于 Windows/macOS/Linux、容器与 CI。按格式拆分为独立 NuGet 包，同一引擎可供 .NET 应用、PowerShell（PSWriteOffice）、CLI（dotnet tool）、AI agent（MCP server）、桌面应用 Studio 与浏览器（WebAssembly）使用。转换结果附损失报告，可设 FailOnLoss 中止有损写出。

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

- 96 种格式、349 条转换路由，转换附损失报告并可 FailOnLoss 阻止有损输出
- 免 Office、免 COM、免原生依赖，支持 NativeAOT 与 WebAssembly
- OfficeDocumentReader 将文档读为文本/表格/元数据/带位置的分块，供索引或 AI 管线
- 同一引擎以 NuGet 包、PowerShell 模块、dotnet tool、MCP server、桌面与浏览器形态提供

## 适用场景

- 在 .NET 服务中生成 Word/Excel/PPT 并另存 PDF
- 批量转换文件夹中的文档并审查转换损失
- 将扫描件经 OCR 提取为带分块的文本供检索/索引
- 通过 MCP server 让 AI agent 读取、搜索和转换文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L24: - **No Office, no COM, no native dependencies.** The engines are managed code that runs on Windows, macOS and Linux

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 622 --> 763
    line [644, 645, 647, 648, 633, 666, 683, 686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 752]
```

2026-10-30 644 → 2026-12-02 752（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6a7a529a1ed2` · [字段定义](../../DATASET.md)*
