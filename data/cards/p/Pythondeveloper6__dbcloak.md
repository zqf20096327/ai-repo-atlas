# Pythondeveloper6/dbcloak

⭐ 5 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Pythondeveloper6/dbcloak) · [官网](https://pythondeveloper6.github.io/dbcloak/) · 个人维护

**给开发者提供数据库与 LLM 间的可逆数据脱敏中间件**

dbcloak 位于 Python 应用与 LLM SDK 之间的数据脱敏中间件：在数据离开应用前把敏感列替换为会话级可逆令牌，返回时再还原。支持 Django ORM、SQLAlchemy、原生 SQL/DB-API、Pydantic 与普通字典输入；提供基于 schema 的策略提取（未分类字段直接丢弃）、跨表共享令牌命名空间保持 join 完整性、fail-closed 的 CI schema 漂移检查、SQL AST Guard 阻止 LLM SQL 外泄，以及加密 vault 中存储令牌化聊天记录并在读取时按 RBAC 还原。零核心依赖，纯 Python（>=3.10）。README 明确其不提供法律意义上的匿名化。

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

- 基于 schema 的策略驱动脱敏：被丢弃列在 Django QuerySet 的 SQL 层不被选取
- 跨表共享令牌命名空间，保持 join 引用完整性
- fail-closed schema 漂移检查，可在 pytest/CI 中执行
- SQL AST Guard 与 @s.cloak_tool() 阻止 SQL 外泄与工具调用令牌走私

## 适用场景

- 把数据库中的 PII 数据交给 LLM 处理前做脱敏
- 在 CI 中拦截未分类的敏感新增列
- 安全存储并回放 LLM 聊天历史
- 为 MCP 数据库 agent 提供工具层脱敏

## 场景标签

 · 领域:LLM 基础设施/数据安全

## 证据(README 行号)

> L7: **Schema-aware, policy-driven, reversible data-masking middleware between Python databases/ORMs and LLMs.**
> L24: `dbcloak` sits between your database/ORM (Django ORM, SQLAlchemy, raw SQL / DB-API, Pydantic, or plain dicts) and a
> L121: Block LLM SQL exfiltration (`SELECT *`, `SELECT ssn AS status`, `HEX(ssn)`, CTE leaks, `DELETE`) **before executio

## 星数曲线

```mermaid
xychart-beta
    title "Pythondeveloper6/dbcloak 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9c19ededd192` · [字段定义](../../DATASET.md)*
