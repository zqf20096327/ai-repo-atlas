# melihbirim/csvql

⭐ 33 · Zig · MIT · 推送 2026-12-31 · [GitHub](https://github.com/melihbirim/csvql) · [官网](https://melihbirim.github.io/csvql/) · 个人维护

**对 CSV 就地执行只读 SQL 的单二进制 CLI，附 MCP 服务**

csvql 用单个 Zig 二进制对本地 CSV/TSV/XLSX 首表直接运行 SELECT 查询，无需导入或起数据库；支持管道输入、简单条件模式与 JSON/JSONL/Markdown 输出。只读且无网络代码，聚合查询内存占用平坦。附带 MCP 服务器模式，供 AI agent 在限定文件夹内查询并限制结果行数。限制包括无完整 SQL（无窗口函数、仅限内/左连接）、不支持 Parquet/JSON 输入。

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

- 单二进制就地查询，无导入、无服务、无数据库
- 只读且无网络代码，支持 --schema 查看文件结构
- MCP 服务器模式限制单文件夹并截断约 100 行结果
- 提供 brew/pip/npm 与预编译二进制多种安装方式

## 适用场景

- 在终端直接对本地 CSV 跑聚合与筛选查询
- 让 AI agent 通过 MCP 安全查询指定目录下的表格数据
- 浏览器中拖入 CSV 试查询，文件不上传

## 场景标签

 · 领域:数据查询/命令行工具

## 证据(README 行号)

> L7: **csvql runs SQL `SELECT` on CSV files where they sit.** One binary: no import, no server, no database.
> L45: - **An MCP server for agents.** `csvql --mcp` gives an agent the same queries, confined to one folder, with results

## 星数曲线

```mermaid
xychart-beta
    title "melihbirim/csvql 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-04 32 → 2027-01-02 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `89c317fff7b4` · [字段定义](../../DATASET.md)*
