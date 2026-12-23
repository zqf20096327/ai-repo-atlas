# melihbirim/csvql

⭐ 33 · Zig · MIT · 推送 2026-12-22 · [GitHub](https://github.com/melihbirim/csvql) · [官网](https://melihbirim.github.io/csvql/) · 个人维护

**给 AI agent 提供只读 CSV SQL 查询的 MCP 服务器**

以单个 Zig 二进制分发的只读 CSV 查询引擎与 MCP 服务器：对就地存放的 CSV/TSV/xlsx 运行 SELECT，无需导入或建库。面向让 AI agent 查询本地数据的场景，通过构建实现安全——解析器无写语句、二进制无网络代码，--mcp 模式限定可访问目录并限制输出行数与 JOIN 规模。仅支持内/左连接与有限子查询，不支持 Parquet/JSON 输入。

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

- 构建级只读：无写语句、无网络代码、默认目录沙箱（--root）
- MCP 输出上限约 100 行/12 KB，--deny-columns 屏蔽隐私列，--audit 输出 JSONL 审计记录
- 聚合使用累加器而非装载数据集，0.7 GB 与 8 GB 文件内存均约 74 MB
- 单二进制分发，另提供 Python/Node 库（csvql-query）

## 适用场景

- 让 Claude Code/Claude Desktop 等 agent 用 SQL 查询本地大 CSV 文件
- 远程服务器数据就地查询，仅 SQL 与小结果走网络
- 对含敏感列的数据做受控分析，屏蔽指定列

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Give an AI agent SQL over your CSV files, not your computer.** Out of the box it can't write, can't reach the netw
> L11: csvql (published as `csvql-query` on npm and PyPI, `csvql` on Homebrew) runs `SELECT` on CSV files where they sit: 
> L58: ## For agents (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "melihbirim/csvql 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-18", "2026-12-23"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-24 31 → 2026-12-23 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `62e5b20e1bb4` · [字段定义](../../DATASET.md)*
