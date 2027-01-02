# haris-musa/excel-mcp-server

⭐ 4,462 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/haris-musa/excel-mcp-server) · [官网](https://excelmcpserver.com) · 个人维护

**让 Claude/Cursor 等 AI 客户端创建和编辑 Excel 文件的 MCP 服务器**

开源的 Model Context Protocol (MCP) 服务器，供 Claude、Cursor、VS Code Copilot、Codex 等 AI 客户端调用工具来创建、读取和编辑 Excel 文件，覆盖图表、PivotTable、切片器、公式等，基于 openpyxl 构建，无需安装 Microsoft Excel，支持 Windows/macOS/Linux。内置 479 个函数的公式计算引擎，无需打开 Excel 即可算出公式值；支持大文件流式读取与局部解析、可选文件夹隔离、只读模式、VBA 读取（写入需 opt-in）。通过 uvx 运行，也提供 Claude Desktop 的 .mcpb 安装包与 Docker 部署。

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

- 内置公式引擎（479 函数），无需 Excel 即可计算并保存公式结果
- 支持创建图表、真实 PivotTable、切片器、迷你图与条件格式
- 大文件处理：流式分页读取与仅解析触及行的编辑
- 安全机制：文件夹隔离、只读模式、localhost-only HTTP、原子保存

## 适用场景

- 让 Claude/Cursor 等 AI 客户端直接生成和修改 Excel 报表
- 无 Microsoft Excel 的环境（Linux 服务器）中处理 xlsx 文件
- 通过 AI 追踪公式引用链并定位数值错误
- 团队通过 HTTP 远程部署，集中管理可访问的工作簿目录

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: An open-source Model Context Protocol (MCP) server that lets
> L15: charts, PivotTables, formulas, tables and more. It is built on `openpyxl`, needs **no Microsoft
> L78: server with `uvx excel-mcp-server stdio`; replace `/path/to/workbooks` with the folder the

## 星数曲线

```mermaid
xychart-beta
    title "haris-musa/excel-mcp-server 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4391 --> 4463
    line [4397, 4402, 4404, 4408, 4413, 4415, 4418, 4420, 4426, 4430, 4428, 4430, 4432, 4433, 4434, 4438, 4440, 4443, 4444, 4449, 4450, 4457, 4457]
```

2026-12-04 4,397 → 2027-01-02 4,457（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ce08802559bd` · [字段定义](../../DATASET.md)*
