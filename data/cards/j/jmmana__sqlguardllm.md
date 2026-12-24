# jmmana/sqlguardllm

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jmmana/sqlguardllm) · [官网](https://jmmana.github.io/sqlguardllm/) · 组织维护

**给 LLM 应用与 agent 做基于语法树的 SQL 防火墙**

以 Python 包为核心、同时发布 npm 与 NuGet 客户端的 SQL 校验与重写库：用 sqlglot 解析语句后在语法树上判定，强制只读单语句、表/列白名单、按用户的行级过滤与行数上限，覆盖 30+ 方言，无法解析即拒绝。可嵌入代码，也可作为只读 MCP server 供 Claude Desktop、Cursor、VS Code 使用。无模型参与、无网络调用，同输入得同决策；支持 1.2 版核心 API 与 15 个违规码的 semver 承诺。局限包括自由文本列不隐藏、聚合推断、信任策略文件本身。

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

- 基于 sqlglot 语法树判定，支持 CTE/子查询/UNION 等深度的写操作拦截
- 行级安全重写与列脱敏（null/redact/hash/partial）、k-匿名、aggregate_only
- 只读 MCP server，可代理已有数据库 MCP 服务（proxy 模式）
- 内置 69 攻击/34 合法查询基准与 169 例对抗语料 CI

## 适用场景

- 给 text-to-SQL 与数据 agent 加一道执行前的 SQL 守卫
- 多租户场景按用户身份自动注入行过滤条件
- 通过 MCP 让桌面客户端以只读方式查询数据库

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### The SQL firewall for LLM apps and agents.
> L31: **The pitch.** Give an AI assistant a SQL tool, and a prompt injection is all it takes to make it read `users.ssn`.
> L74: > **New: sqlguardllm is now listed in LangChain's integration catalog.** Since December 1, 2026, `langchain-sqlguar

## 星数曲线

```mermaid
xychart-beta
    title "jmmana/sqlguardllm 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 32
    line [9, 16, 19, 20, 22, 24, 26, 27, 29, 30]
```

2026-11-27 9 → 2026-12-24 30（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `e71a3466587d` · [字段定义](../../DATASET.md)*
