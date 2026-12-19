# jmmana/sqlguardllm

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jmmana/sqlguardllm) · [官网](https://jmmana.github.io/sqlguardllm/) · 个人维护

**面向 LLM agent 的 SQL 防火墙：校验并重写生成的 SQL**

在模型与数据库之间拦截并校验 LLM 生成的 SQL：基于 sqlglot 解析语法树做判定，而非关键词黑名单，限制为只读语句、表和列白名单、按用户的行级过滤与行数上限，支持 30+ 方言；拒绝写操作、DDL、堆叠语句与无法解析的 SQL，输出重写后的 SQL。以 Python 库为主，提供 npm/NuGet 客户端、只读 MCP server（适配 Claude Desktop/Cursor/VS Code）与 LangChain 集成包。限制仅保护具名列，策略本身需可信，且不阻止注入本身。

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

- 基于 sqlglot 语法树判定而非关键词黑名单，30+ SQL 方言
- 行级安全：表自动改写为带用户过滤的派生表，支持掩码与 k-匿名
- 只读 MCP server，适配 Claude Desktop/Cursor/VS Code
- 审计日志中字面量脱敏，提供基准测试与对抗语料

## 适用场景

- 为 text-to-SQL / 数据 agent 的 SQL 工具加防护
- 通过 MCP server 让 AI 助手只读访问数据库
- 多租户场景下按用户行级过滤模型生成的查询

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Your model writes SQL. **sqlguardllm** decides on the syntax tree, not on the text, so it can only read what it may 
> L29: **The pitch.** Give an AI assistant a SQL tool, and a prompt injection is all it takes to make it read `users.ssn`.

## 星数曲线

```mermaid
xychart-beta
    title "jmmana/sqlguardllm 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19"]
    y-axis "stars" 8 --> 27
    line [9, 16, 19, 20, 22, 24, 26, 26]
```

2026-11-27 9 → 2026-12-19 26（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2aec78e4ca50` · [字段定义](../../DATASET.md)*
