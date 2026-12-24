# melihbirim/csvql

⭐ 33 · Zig · MIT · 推送 2026-12-23 · [GitHub](https://github.com/melihbirim/csvql) · [官网](https://melihbirim.github.io/csvql/) · 个人维护

**面向 AI agent 的就地 SQL 查询 CSV 的只读引擎与 MCP 服务器**

单个 Zig 编译的二进制，对 CSV/TSV/.xlsx 首表直接执行 SQL SELECT 查询，无需导入数据库或启动服务。支持简单查询模式、管道输入、JSON/JSONL/Markdown 输出与 schema 查看。只读设计：无写操作 SQL、二进制无网络代码；聚合查询内存平坦。通过 `csvql --mcp` 提供 MCP 服务器，限定单目录访问并限制每调用约 100 行结果。提供 brew/pip/npm 安装途径与 Python/Node/Zig 库 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制就地查询 CSV，无导入、无服务端、只读无网络
- 内置 MCP 服务器，供 agent 查询并限制目录范围与返回行数
- brew/pip/npm 三种安装途径及 Python/Node/Zig 库 API
- SQL 子集设计，不支持的操作报错而非返回错误数据

## 适用场景

- 对本地大型 CSV 文件直接跑聚合查询而无需建库导入
- 让 Claude 等 MCP 客户端以受限方式查询本地数据目录
- 在脚本或管道中用 SQL 或简单模式过滤提取数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **csvql runs SQL `SELECT` on CSV files where they sit.** One binary: no import, no server, no database.
> L43: - **An MCP server for agents.** `csvql --mcp` gives an agent the same queries, confined to one folder, with results

## 星数曲线

```mermaid
xychart-beta
    title "melihbirim/csvql 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-18", "2026-12-24"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-25 31 → 2026-12-24 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5aecfc4bf6a6` · [字段定义](../../DATASET.md)*
