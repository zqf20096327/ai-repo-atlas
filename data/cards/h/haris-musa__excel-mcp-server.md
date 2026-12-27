# haris-musa/excel-mcp-server

⭐ 4,444 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/haris-musa/excel-mcp-server) · [官网](https://excelmcpserver.com) · 个人维护

**让 AI 客户端创建和编辑 Excel 文件的 MCP 服务器**

基于 openpyxl 的 Model Context Protocol 服务器，供 Claude、Cursor、VS Code Copilot、Codex 等 AI 客户端调用，以工具形式创建、读取和编辑 Excel 文件，覆盖图表（含 Excel 2016 新类型）、PivotTable、切片器、公式（内置 479 函数计算引擎）、条件格式、数据验证、VBA 读取等；无需安装 Microsoft Excel，支持 Windows/macOS/Linux。通过 uvx 运行 stdio 或 Streamable HTTP 模式，提供 Docker 部署、文件夹白名单、只读模式、Bearer token 鉴权与按区域裁剪工具以节省上下文。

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

- 内置公式计算引擎（479 函数，25000+ 真实公式校验），无需 Excel 即可计算
- 创建真实 PivotTable、切片器、时间线与多种图表类型
- 大文件流式读取与增量解析，200,000 行工作表操作以秒计
- --allow-dir 文件夹白名单、只读模式、原子保存与 Bearer token 鉴权

## 适用场景

- 让 Claude Desktop 或 Cursor 直接生成带图表和透视表的 Excel 报表
- AI 客户端批量读写与格式化工作簿而不安装 Excel
- 通过 HTTP 模式远程调用并配合 token 鉴权共享访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: An open-source Model Context Protocol (MCP) server that lets
> L15: charts, PivotTables, formulas, tables and more. It is built on `openpyxl`, needs **no Microsoft
> L76: server with `uvx excel-mcp-server stdio`; replace `/path/to/workbooks` with the folder the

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e78e45f14be0` · [字段定义](../../DATASET.md)*
