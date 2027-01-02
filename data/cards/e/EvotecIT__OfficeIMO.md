# EvotecIT/OfficeIMO

⭐ 792 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 组织维护

**免 COM 的 .NET Office 文档创建/读取/转换库，供开发者与 AI agent 调用**

一组 MIT 许可、不依赖 Microsoft Office 与 COM 的 .NET 托管代码库，覆盖 Word/Excel/PowerPoint/PDF 等 103 种格式的创建、读取、编辑与 380 条转换路由，转换时输出丢失内容报告并可配置 LossPolicy 阻止有损写入。同一引擎可经 NuGet 包、PowerShell 模块、officeimo 命令行、MCP server（供 Claude Code/Codex/VS Code/Cursor 等 agent 使用）、桌面应用与浏览器 WASM 工具运行。OfficeDocumentReader 可将文档读取为文本/表格/分块供索引或 AI 管线使用；OCR 为可选 provider；提供安全清理、可访问性检查与签名功能。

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

- 103 格式、380 条转换路由，转换返回丢失报告并支持 LossPolicy.Fail
- MCP server 与 Document Tools 插件接入 Claude Code/Codex/VS Code/Cursor 等 agent
- OfficeDocumentReader 输出带来源位置的分块，供搜索与 AI 管线
- NativeAOT 与 WebAssembly 构建，浏览器工具本地运行不上传文件

## 适用场景

- 在 .NET 服务中生成/转换 Word、Excel、PPT、PDF 而不装 Office
- 为 RAG/索引管线批量抽取文档文本与分块
- 让 AI agent 通过 MCP server 读写和转换文档
- 批量文档的元数据清理、可访问性检查与签名

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L18: |An AI agent|The same tool as an MCP server, with the Document Tools plugin for Claude Code, Codex, VS Code and Cur
> L55: 103 formats and 380 conversion routes. Every route runs from .NET; 103 run from the `officeimo` CLI, 103 in Studio,

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 749 --> 793
    line [752, 756, 758, 759, 761, 764, 767, 768, 769, 770, 771, 770, 772, 774, 775, 776, 777, 789, 790, 790]
```

2026-12-03 752 → 2027-01-02 790（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `305d7b1b1940` · [字段定义](../../DATASET.md)*
