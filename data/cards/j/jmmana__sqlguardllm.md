# jmmana/sqlguardllm

⭐ 31 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jmmana/sqlguardllm) · [官网](https://jmmana.github.io/sqlguardllm/) · 个人维护

**LLM 应用的 SQL 防火墙：执行前校验并改写生成 SQL**

sqlguardllm 定位于模型与数据库之间：用 sqlglot 解析 agent 发出的 SQL，在语法树上做决策，只放行单条只读语句、白名单表和列，并按用户注入行过滤与行数上限，输出的是从验证后的树重新生成的 SQL。可嵌入代码调用，也可作为只读 MCP server 运行，提供 Python、Node.js 和 .NET 客户端，支持 30+ 方言。限制方面：不扫描提示词或回复文本、不阻止注入本身、自由文本列中的敏感数据不受保护、策略本身须可信且仍建议只读数据库账号。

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

- 基于 sqlglot 语法树决策，拒绝无法解析的 SQL，同一输入决策确定
- 隐藏列在 *、别名、UNION、CTE、子查询等场景下保持不可见
- 提供只读 MCP server，可接入 Claude Desktop、Cursor、VS Code
- 每条决策产生审计事件，日志中字面量替换为 ?，不记录行数据

## 适用场景

- 给 agent 或 text-to-SQL 应用的 SQL 工具加执行前防护
- 多租户场景按用户注入行级过滤
- 通过 MCP 数据库工具限制模型只能只读查询
- 在 CI 中用红队基准测试自制 SQL 校验逻辑

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Your model writes SQL. **sqlguardllm** decides on the syntax tree, not on the text, so it can only read what it may 
> L58: **The pitch.** Give an AI assistant a SQL tool, and a prompt injection is all it takes to make it read `users.ssn`.

## 星数曲线

```mermaid
xychart-beta
    title "jmmana/sqlguardllm 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 19 --> 32
    line [20, 22, 24, 26, 27, 29, 30, 31, 31]
```

2026-12-04 20 → 2027-01-02 31（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `28f6b11706f8` · [字段定义](../../DATASET.md)*
