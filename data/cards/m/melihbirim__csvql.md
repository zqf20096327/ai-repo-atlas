# melihbirim/csvql

⭐ 33 · Zig · MIT · 推送 2026-12-18 · [GitHub](https://github.com/melihbirim/csvql) · [官网](https://melihbirim.github.io/csvql/) · 个人维护

**让 AI agent 在本地以只读 SQL 查询 CSV 文件的 MCP 服务器**

csvql 以单个 Zig 二进制运行 SELECT 于 CSV/TSV/xlsx 原地，无需导入或服务器，并作为 MCP 服务器供 agent 调用。安全机制包括：SQL 解析器无写语句、二进制无网络代码、--mcp 默认限制在工作目录内、--deny-columns 屏蔽私有列、单次调用输出约 100 行/12 KB 上限、--audit 记录 JSONL 审计日志。发布于 npm、PyPI、Homebrew 与 GitHub Releases 预编译包，也提供 Python/Node 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 模式输出上限约 100 行/12 KB，防止填满模型上下文
- 只读与无网络代码按构造实现，支持 --root 目录限制与 --deny-columns 列级屏蔽
- 聚合查询内存恒定（8 GB 文件约 74 MB），附带性能复现脚本
- 提供 csv_query/csv_schema/csv_list 三个 MCP 工具与 Claude Code/Claude Desktop 一键注册

## 适用场景

- 让 agent 直接查询本地或服务器上的大 CSV 文件而不移动数据
- 限制 agent 只能读指定目录和指定列
- 通过 SSH 在数据所在服务器上运行，仅传回 SQL 与小结果集

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: csvql (published as `csvql-query` on npm and PyPI, `csvql` on Homebrew) runs `SELECT` on CSV files where they sit: 

## 星数曲线

```mermaid
xychart-beta
    title "melihbirim/csvql 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-20 31 → 2026-12-19 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c7af0d58813b` · [字段定义](../../DATASET.md)*
