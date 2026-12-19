# alexeyban/EKOS

⭐ 31 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/alexeyban/EKOS) · [官网](https://ekos.dev) · 个人维护

**把代码、数据库与文档编译成可溯源知识图谱供 AI agent 查询**

EKOS 读取代码、SQL、数据库目录、ETL 作业与文档，用确定性解析编译成含表、函数、作业及其关联的知识图谱，经人工签核后通过只读 MCP 服务器提供给 agent，每条事实附文件与行号证据，冲突来源并报告不裁决。单个 Rust 二进制本地运行，编译阶段零模型调用；另提供 CLI、Web 控制台、Python 库及 Lakehouse/Migrate 附属组件。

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

- 确定性编译：同一输入产生相同图谱，编译无需模型调用
- 每条事实带文件/行号/语句/提交级证据，冲突报告不选边
- 通过只读 MCP 服务器接入 Claude Code、Claude Desktop、VS Code
- 覆盖代码、SQL、活数据库目录、dbt/Pentaho/Talend ETL 与文档

## 适用场景

- agent 改表前追溯代码、SQL、视图与 ETL 的完整影响链
- 让 agent 基于已签核的 schema 生成并自查 SQL
- 审计文档、代码与数据之间不一致的地方
- 把 Pentaho/Talend 作业翻译为 dbt 并生成 Iceberg 管道

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L29: MCP.
> L134: 4. **Serve.** Agents read the ledger through a read-only MCP server. People use the CLI or the web

## 星数曲线

```mermaid
xychart-beta
    title "alexeyban/EKOS 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-20 28 → 2026-12-19 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `92a70b2bfef4` · [字段定义](../../DATASET.md)*
