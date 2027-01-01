# Polign/recall

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Polign/recall) · [官网](https://polign.com/recall) · 组织维护

**为 AI agent 提供持久记忆与状态存储，运行在用户自有数据库上**

Go 库与 MCP server，存储 agent 记忆与状态：事实带修正链（单值谓词自动替换且保留旧值）、逐条 history/as_of/diff 时间线、来源逐字引用校验、目标计划等工作状态与 agent 进程恢复、崩溃时未确认工具调用的记录与人工 settle。默认使用内置本地数据库，也可接 PostgreSQL、MongoDB 或 Qdrant。提供 Python 客户端、recall 二进制（MCP 与 HTTP）、CLI 检查命令，Apache 2.0，无需账号、模型或 API key 即可启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实修正机制：单值谓词替换旧值，旧值保留并可追溯历史
- 来源校验：摘要须在原文逐字出现，否则拒绝写入
- agent 状态恢复：resume 加租约，token 预算内重建上下文
- 崩溃保护：工具调用先记录后执行，未确认调用不盲目重试

## 适用场景

- 给长期运行的 coding/助手类 agent 加持久记忆
- 多 agent 共享一份记忆并按命名空间隔离
- agent 进程崩溃后从记录恢复继续任务
- 审查某时间点 agent 曾相信什么、 belief 如何变化

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: Memory is what the agent knows. State is where the agent is. Recall is a Go
> L27: library, a `recall` binary that serves the same operations as
> L29: client. It stores everything in a database you run: polign_db, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "Polign/recall 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f034a4fe310c` · [字段定义](../../DATASET.md)*
