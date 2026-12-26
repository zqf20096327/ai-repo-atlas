# haris-musa/excel-mcp-server

⭐ 4,440 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/haris-musa/excel-mcp-server) · [官网](https://excelmcpserver.com) · 个人维护

**MCP 服务器：让 Claude/Cursor 等 AI 客户端创建和编辑 Excel 文件**

基于 openpyxl 的 Model Context Protocol 服务器，为 Claude、Cursor、VS Code Copilot、Codex 等 AI 客户端提供操作 Excel 文件的工具集：创建图表（含 Excel 2016 新图表类型）、真实 PivotTable、切片器、公式计算（内置 479 函数引擎）、条件格式、CSV 导入导出与 VBA 宏读写（默认关闭写入）。不依赖 Microsoft Excel，支持 Windows/macOS/Linux；提供文件夹 confinement、只读模式、localhost-only HTTP、原子保存等安全机制，并支持大文件流式读取。通过 uvx 运行，支持 stdio 与 Streamable HTTP 两种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置公式引擎（479 函数）无需 Excel 即可计算公式并回读值
- 提供约 70 个工具覆盖图表、PivotTable、切片器、格式、CSV 与 VBA 读写
- 大文件流式读取与按行解析编辑，内存占用有界
- 安全机制：文件夹 confinement、只读模式、Bearer token、原子保存

## 适用场景

- 用自然语言让 AI 生成带图表和 PivotTable 的报表
- 在无 Microsoft Excel 的服务器环境读写 .xlsx 文件
- 让 AI 助手批量整理、格式化和校验表格数据

## 场景标签

 · 领域:AI 客户端工具/办公自动化

## 证据(README 行号)

> L13: An open-source Model Context Protocol (MCP) server that lets
> L15: charts, PivotTables, formulas, tables and more. It is built on `openpyxl`, needs **no Microsoft

## 星数曲线

```mermaid
xychart-beta
    title "haris-musa/excel-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4316 --> 4451
    line [4327, 4328, 4372, 4388, 4390, 4394, 4397, 4402, 4404, 4408, 4413, 4415, 4418, 4420, 4426, 4430, 4428, 4430, 4432, 4433, 4434, 4438, 4440]
```

2026-11-27 4,327 → 2026-12-26 4,440（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0e83b0bc033e` · [字段定义](../../DATASET.md)*
