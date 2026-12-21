# ilia-sokolov/OfficeAgent.NET

⭐ 32 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ilia-sokolov/OfficeAgent.NET) · [官网](https://ilia-sokolov.github.io/OfficeAgent.NET/) · 个人维护

**让 AI agent 或 .NET 应用安全编辑 Word/PPT/Excel 的库与 MCP 服务器**

基于 Microsoft Open XML SDK 的文档自动化引擎，无需安装 Office 即可运行；以四种形式提供：MCP 服务器、Microsoft Agent Framework/.Extensions.AI 工具、.NET API 和 PyPI 上的 Python 库。每次修改是带类型校验的 plan，先预览、检查失败则不写入；支持以 Word 可接受/拒绝的修订（tracked changes）方式编辑条款，保留样式、编号、页眉与批注。文档访问支持文件系统边界根、SharePoint、iManage、Google Drive、Box、Azure Blob 与 S3，并输出 SHA-256 apply 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- typed plan 预览后写入，检查失败不落盘，返回 SHA-256 apply 凭据
- 以 Word 原生修订（tracked changes）记录编辑，仅标记改动词
- 同一引擎提供 MCP server / Agent Framework 工具 / .NET API / Python 库四种形态
- 支持模板填充、报告刷新、批量翻译与最多 100 个文档的批量计划

## 适用场景

- 让 Claude Code/Copilot 等 agent 按公司模板填写 Word 合同并保留格式
- 以可接受/拒绝的修订方式生成合同红线条款修改
- 从 Excel 工作簿刷新 Word 报告或 PPT 中的数字与图表
- 跨 SharePoint、S3、Google Drive 等存储批量执行文档修改计划

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: OfficeAgent.NET lets an AI agent or a .NET application edit your own Word, PowerPoint
> L50: - an MCP server for agents that support the Model Context Protocol;
> L71: |Agent and application integration|Use MCP over stdio or HTTP, Microsoft Agent Framework tools, or the direct .NET 

## 星数曲线

```mermaid
xychart-beta
    title "ilia-sokolov/OfficeAgent.NET 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-21"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-06 31 → 2026-12-21 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `deee3845686c` · [字段定义](../../DATASET.md)*
