# ilia-sokolov/OfficeAgent.NET

⭐ 32 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ilia-sokolov/OfficeAgent.NET) · [官网](https://ilia-sokolov.github.io/OfficeAgent.NET/) · 个人维护

**让 AI agent 或 .NET 应用安全编辑 Word/PPT/Excel 的结构化自动化库**

基于 Microsoft Open XML SDK 的 Office 文档自动化库，无需安装 Office 即可运行，支持 Word .docx、PowerPoint .pptx 与 Excel .xlsx 的创建与编辑：填充模板内容控件与书签、在模板版式上生成幻灯片、重算 Excel 公式、以 tracked changes 记录修订。每次修改以类型化计划预览，校验失败则不写入。同一引擎以 MCP 服务器、Microsoft Agent Framework 工具、.NET API 与 PyPI Python 库四种形式提供，并接入 SharePoint、S3 等文档源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化编辑计划先预览后写入，校验失败不落盘
- 以 tracked changes 形式应用修订，Word 可接受或拒绝
- 四种形态：MCP 服务器 / Agent Framework 工具 / .NET API / Python 库
- 支持 SharePoint、iManage、Google Drive、S3 等文档连接

## 适用场景

- 让 Claude Code / Copilot 等代理按模板批量生成合同与报告
- 以 tracked changes 方式做合同条款修订供法务审阅
- 从 Excel 工作簿刷新 Word 报告或 PPT 中的数字与图表
- 跨最多 100 份文档应用同一批量编辑计划

## 场景标签

 · 领域:办公文档自动化/Agent 工具

## 证据(README 行号)

> L15: OfficeAgent.NET lets an AI agent or a .NET application edit your own Word, PowerPoint
> L36: |Claude Code, Codex or any MCP client, with no .NET installed|`uvx officeagent-mcp --stdio`, pointed at a folder as
> L38: |A .NET application, with or without an agent|`dotnet add package OfficeAgent.Word`, then Getting started|
> L80: - a Python library, `officeagent` on PyPI, for Python code and agents that run it.

## 星数曲线

```mermaid
xychart-beta
    title "ilia-sokolov/OfficeAgent.NET 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-06 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `43358abd0768` · [字段定义](../../DATASET.md)*
