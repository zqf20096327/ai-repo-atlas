# haris-musa/excel-mcp-server

⭐ 4,415 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/haris-musa/excel-mcp-server) · [官网](https://excelmcpserver.com) · 个人维护

**让 Claude/Cursor 等 AI 客户端创建和编辑 Excel 文件的 MCP 服务器**

基于 openpyxl 的 Model Context Protocol 服务器，向 Claude Desktop、Claude Code、Cursor、VS Code Copilot、Codex、Gemini CLI、Devin 等 AI 客户端提供 Excel 读写工具：图表、数据透视表、切片器、公式（内置 479 函数的计算引擎）、条件格式、CSV 导入导出、VBA 读取等，无需安装 Microsoft Excel。支持 stdio 与 Streamable HTTP 两种运行方式，提供文件夹白名单、只读模式、文件与单元格上限、本地监听与 Bearer token 等安全配置。需 uv 运行，也可用 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议向多类 AI 客户端提供约 50 个 Excel 操作工具
- 内置公式计算引擎（479 函数），无需 Excel 即可算值
- 大文件流式读取与按行解析编辑，内存占用有上限控制
- 支持 --allow-dir 目录隔离、只读模式与 HTTP Bearer token 认证

## 适用场景

- 让 AI 助手帮我生成带图表和数据透视表的报表
- 用自然语言批量整理和清洗 Excel 数据
- 在无 Office 的服务器上用 AI 处理 .xlsx 文件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: An open-source Model Context Protocol (MCP) server that lets
> L15: charts, PivotTables, formulas, tables and more. It is built on `openpyxl`, needs **no Microsoft
> L87: claude mcp add excel --scope user -- uvx excel-mcp-server stdio --allow-dir /path/to/workbooks

## 星数曲线

```mermaid
xychart-beta
    title "haris-musa/excel-mcp-server 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4281 --> 4427
    line [4293, 4297, 4303, 4307, 4310, 4312, 4313, 4315, 4318, 4320, 4322, 4324, 4327, 4328, 4372, 4388, 4390, 4394, 4397, 4402, 4404, 4408, 4413, 4415, 4415]
```

2026-11-12 4,293 → 2026-12-11 4,415（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `31b21a0a1d73` · [字段定义](../../DATASET.md)*
