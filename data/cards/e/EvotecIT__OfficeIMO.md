# EvotecIT/OfficeIMO

⭐ 775 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 COM 的 .NET Office/PDF 文档创建读取转换库**

MIT 许可的 .NET 库集，覆盖 Word、Excel、PowerPoint、PDF、Visio、OneNote、邮件、电子书等 102 种格式与 379 条转换路由，可创建、读取、编辑、转换并提取文档内容，无需 Microsoft Office 或 COM。按格式拆分为独立 NuGet 包，同一引擎以库、PowerShell 模块、CLI、桌面应用与浏览器（WebAssembly）形式提供，并提供 MCP server 供 AI agent 调用；转换返回损失报告，读取器输出带位置的分块文本供索引或 AI 管线使用。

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

- 102 种格式、379 条转换路由，转换返回丢失内容报告并可 Fail 策略中止
- 无需 Microsoft Office/COM/原生依赖，纯托管代码运行于 Windows/macOS/Linux
- 提供 MCP server（officeimo mcp serve）供 Claude Code/Codex/VS Code/Cursor 等 agent 调用
- OfficeDocumentReader 输出文本/表格/元数据/带位置分块，用于检索与 AI 管线，隐藏内容可先标记

## 适用场景

- 在 .NET 服务或容器里批量生成和转换 Word/Excel/PPT/PDF 文档
- 为 RAG 或搜索索引批量读取各格式文档并分块
- 通过 MCP 让 AI agent 读写转换本地文档
- 在不安装 Office 的 CI 环境中做文档转换与校验

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 740 --> 778
    line [743, 749, 750, 752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772, 774, 775, 775]
```

2026-11-27 743 → 2026-12-26 775（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5fd60148eddd` · [字段定义](../../DATASET.md)*
