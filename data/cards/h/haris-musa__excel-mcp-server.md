# haris-musa/excel-mcp-server

⭐ 4,443 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/haris-musa/excel-mcp-server) · [官网](https://excelmcpserver.com) · 个人维护

**MCP 服务器：让 Claude/Cursor 等 AI 客户端创建与编辑 Excel 文件**

基于 openpyxl 的 Model Context Protocol 服务器，向 Claude、Cursor、VS Code Copilot、Codex 等 AI 客户端暴露约 50 个 Excel 工具：读写单元格、创建图表与数据透视表、切片器、公式计算（内置 479 函数引擎，无需 Microsoft Excel）、条件格式、CSV 导入导出、VBA 读取等。大文件采用流式读取与按行解析以控制内存；支持文件夹 confinement、只读模式、本地 HTTP 与 Bearer token 认证；需 uv 运行，支持 stdio 与 Streamable HTTP 两种接入方式，跨 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置公式计算引擎（479 函数），无需安装 Microsoft Excel
- 创建数据透视表、切片器、Sparklines 与多种图表类型
- 大文件流式读取与按行解析，内存占用有界
- 支持文件夹 confinement、只读模式与 HTTP Bearer token 认证

## 适用场景

- 让 Claude/Cursor 直接生成带图表和公式的 Excel 报表
- AI 客户端批量读取、分析现有工作簿数据
- 通过远程 HTTP 部署给团队 AI 客户端共享使用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: An open-source Model Context Protocol (MCP) server that lets
> L14: Claude, Cursor, VS Code Copilot, Codex and other AI clients create, read and edit Excel files:
> L15: charts, PivotTables, formulas, tables and more. It is built on `openpyxl`, needs **no Microsoft

## 星数曲线

```mermaid
xychart-beta
    title "haris-musa/excel-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4317 --> 4454
    line [4328, 4372, 4388, 4390, 4394, 4397, 4402, 4404, 4408, 4413, 4415, 4418, 4420, 4426, 4430, 4428, 4430, 4432, 4433, 4434, 4438, 4440, 4443]
```

2026-11-28 4,328 → 2026-12-27 4,443（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6f38e0563aa2` · [字段定义](../../DATASET.md)*
