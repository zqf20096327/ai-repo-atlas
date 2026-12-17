# ilia-sokolov/OfficeAgent.NET

⭐ 32 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ilia-sokolov/OfficeAgent.NET) · [官网](https://ilia-sokolov.github.io/OfficeAgent.NET/) · 个人维护

**让 AI agent/.NET 应用安全编辑 Word/PPT/Excel 的 MCP 服务器与库**

提供类型化编辑计划机制：每个变更为结构化 JSON 操作，先预览、校验失败则不写入，输出 SHA-256 回执。基于 Microsoft Open XML SDK，无需安装 Office，保持样式、编号、批注与修订标记。同一引擎以三种形式提供：MCP 服务器（stdio/HTTP，可经 PyPI 的 uvx 运行而无需 .NET）、Microsoft Agent Framework/.NET 工具、以及 NuGet 上的 .NET API。支持 tracked changes 修订、模板绑定、批量编辑（单计划最多 100 份文档）以及 SharePoint/S3 等文档源接入。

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

- 类型化编辑计划：预览先行，校验失败不写入，附 SHA-256 回执
- 三种使用形式：MCP 服务器、Microsoft Agent Framework 工具、.NET API
- 以 Word 可接受/拒绝的 tracked changes 形式记录修订
- 支持 SharePoint、Google Drive、S3、Azure Blob 等文档连接

## 适用场景

- 让编码 agent 以 MCP 客户端身份修订合同条款并生成可审阅的修订标记
- 用公司模板批量生成 Word 报告或 PPT 幻灯片
- 从 Excel 工作簿刷新 Word 报告/PPT 中的数字与图表
- 跨文件夹批量替换措辞或翻译段落并保留格式

## 场景标签

 · 领域:文档自动化/Office 工具

## 证据(README 行号)

> L46: - an MCP server for agents that support the Model Context Protocol;
> L48: - a .NET API for applications that want to control the workflow directly.
> L66: |Agent and application integration|Use MCP over stdio or HTTP, Microsoft Agent Framework tools, or the direct .NET 

## 星数曲线

```mermaid
xychart-beta
    title "ilia-sokolov/OfficeAgent.NET 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-17"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-06 31 → 2026-12-17 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8010f6328216` · [字段定义](../../DATASET.md)*
