# ilia-sokolov/OfficeAgent.NET

⭐ 32 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ilia-sokolov/OfficeAgent.NET) · [官网](https://ilia-sokolov.github.io/OfficeAgent.NET/) · 个人维护

**供 AI agent 直接编辑 Word/PPT/Excel 文档的 .NET/Python 库与 MCP server**

OfficeAgent.NET 提供 .NET 库、Python 库（PyPI 包 officeagent）与 MCP server 三种形态，用于编辑既有 DOCX/PPTX/XLSX 文件：以 tracked change 方式修订 Word、保留批注，刷新 PowerPoint 原生图表，计算受支持的 Excel 公式，并可将文档渲染为页面图像供预览校验。本地文件无需安装 Microsoft Office；SharePoint、Google Drive、iManage Work、Box、Azure Blob、S3 需配置连接。通过 dotnet add package、pip、uvx 或 dotnet tool 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎提供 MCP server、.NET API、Python 库及 Agent Framework 工具四种形态
- Word 修订以 tracked change 记录，保留既有批注与修订，支持按计划设置修订身份
- Excel 支持受支持公式的计算并报告跳过单元格与错误
- 可选 .NET 渲染后端（LibreOffice 与 Poppler）将文档输出为页面图像

## 适用场景

- 让 Claude Code/Codex 等 agent 预览并应用合同条款修订，保留法律审阅痕迹
- 从 Excel 工作簿批量刷新 Word 报告或 PowerPoint 幻灯片中的数字与图表
- 在 SharePoint/iManage 等托管存储上对文档做批量替换与模板生成
- 文档段落翻译时保留原格式

## 场景标签

 · 领域:办公文档自动化/AI agent 工具链

## 证据(README 行号)

> L17: OfficeAgent is an open-source .NET library, Python library and MCP server for editing existing Word, PowerPoint and
> L98: - an MCP server for agents that support the Model Context Protocol;
> L99: - tools for Microsoft Agent Framework and `Microsoft.Extensions.AI`;

## 星数曲线

```mermaid
xychart-beta
    title "ilia-sokolov/OfficeAgent.NET 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-25"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-06 31 → 2026-12-25 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2c3e4d5bdffa` · [字段定义](../../DATASET.md)*
