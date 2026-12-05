# ashishsinha1602/schemagate

⭐ 129 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**给 Text-to-SQL 的按权限裁剪 schema 的库**

schemagate 是一个 Python 库，在 Text-to-SQL 流程的 schema 选择环节按调用者的数据库 GRANT 权限过滤表清单，被禁止读取的表不会进入提示词；默认选择器用 BM25 加哈希嵌入器离线运行、不调用模型。支持 LangChain、LlamaIndex、MCP 及任意 SQL agent，覆盖 Postgres、Oracle、MySQL、SQL Server 与 SQLite，另提供 uvx 启动的 MCP 服务器、浏览器演示页和托管版 schemagate.app。依赖仅 SQLAlchemy，可选各数据库驱动与模型 SDK 的 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者 GRANT 裁剪 schema，禁读表不进入提示词
- 选择器本地离线运行（BM25 + 哈希嵌入器），不调用模型
- 提供 MCP 服务器（schemagate-mcp）与本地 studio 页面
- pip 单命令安装，依赖仅 SQLAlchemy，无需 API key

## 适用场景

- 给企业数据仓库上的 SQL agent 加一层按角色的表级访问控制
- 大库上压缩 Text-to-SQL 提示词以降低 token 开销
- 在 Claude Code / VS Code Copilot 里通过 MCP 查询带权限的数据库
- 避免 RLS 静默过滤导致的「查无记录」误导性回答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L207: That's the whole thing. One dependency (SQLAlchemy), no API key, no model
> L235: For Claude, VS Code / Copilot, Cursor, LangGraph or any MCP client. `schemagate-mcp` brings every database

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 122 --> 184
    line [179, 154, 140, 135, 136, 137, 128, 127, 128, 129, 129]
```

2026-11-02 179 → 2026-12-05 129（-50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0bda438c81e1` · [字段定义](../../DATASET.md)*
