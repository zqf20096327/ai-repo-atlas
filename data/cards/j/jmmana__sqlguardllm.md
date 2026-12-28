# jmmana/sqlguardllm

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jmmana/sqlguardllm) · [官网](https://jmmana.github.io/sqlguardllm/) · 个人维护

**给 LLM 应用与 Text-to-SQL 用的策略型 SQL 防火墙**

位于模型与数据库之间的 SQL 校验与改写层：用 sqlglot 解析生成 SQL，基于语法树而非文本判定，强制单条只读语句、白名单表列、按用户行过滤与行数上限，拒绝不可解析语句，支持 30+ 方言；内置只读 MCP server、代理模式、opt-in 受控写入与审计。提供 Python/npm/.NET 客户端与浏览器 playground；限制包括仅保护具名列、策略本身被信任、不拦截 prompt injection 本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 sqlglot 语法树判定，非关键词黑名单，fails closed
- 行级安全改写：表替换为带用户值的过滤派生表
- 只读 MCP server 供 Claude Desktop/Cursor/VS Code 接入
- 169 例对抗语料 + 模糊测试 + 多引擎一致性测试纳入 CI

## 适用场景

- 给 text-to-SQL/data agent 的 SQL 工具加执行前策略校验
- 通过 MCP 只读查询工具防止 agent 读取隐藏列
- 多租户场景按用户自动注入行过滤条件

## 场景标签

`数据分析` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### The SQL firewall for LLM apps and agents.
> L31: **The pitch.** Give an AI assistant a SQL tool, and a prompt injection is all it takes to make it read `users.ssn`.

## 星数曲线

```mermaid
xychart-beta
    title "jmmana/sqlguardllm 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 7 --> 33
    line [9, 16, 19, 20, 22, 24, 26, 27, 29, 30, 31, 31]
```

2026-11-29 9 → 2026-12-28 31（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c5040c090371` · [字段定义](../../DATASET.md)*
