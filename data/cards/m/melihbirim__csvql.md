# melihbirim/csvql

⭐ 33 · Zig · MIT · 推送 2026-12-27 · [GitHub](https://github.com/melihbirim/csvql) · [官网](https://melihbirim.github.io/csvql/) · 个人维护

**给开发者和 AI agent 的 CSV 就地 SQL 查询单二进制工具**

用 Zig 编写的只读 CSV 查询引擎，以单个二进制运行：对 CSV/TSV/xlsx 首表直接执行 SELECT，无需导入数据库或启动服务。支持 GROUP BY、JOIN、聚合与字符串/日期函数，输出 JSON/JSONL/markdown 格式，内存占用在聚合场景下保持平稳。限制包括：只读无网络、不支持 UNION 与窗口函数、不支持 Parquet/JSON 输入。附带 MCP 服务器模式（csvql --mcp），将同一查询能力以受限方式暴露给 agent，并可一键注册到 Claude 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制就地查询 CSV，无导入、无服务端、无网络代码
- MCP 服务器模式限定单文件夹访问，结果每次调用约 100 行封顶
- brew/pip/npm 三渠道分发，含 Python、Node.js 与 Zig 库 API
- 仅支持 SELECT 子集：无 UNION/窗口函数，仅内连接与左连接

## 适用场景

- 在终端直接对大型 CSV 跑聚合统计而不导入数据库
- 让 AI agent 通过 MCP 以沙箱方式查询本地数据文件
- 管道工作流中对 stdin 数据执行 SQL 过滤

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **csvql runs SQL `SELECT` on CSV files where they sit.** One binary: no import, no server, no database.
> L43: - **An MCP server for agents.** `csvql --mcp` gives an agent the same queries, confined to one folder, with results
> L60: cd ~/data && csvql install    # registers csvql in Claude Code and Claude Desktop

## 星数曲线

```mermaid
xychart-beta
    title "melihbirim/csvql 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-28"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-29 32 → 2026-12-28 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `59308e0a2ed8` · [字段定义](../../DATASET.md)*
