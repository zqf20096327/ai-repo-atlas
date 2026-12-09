# oracle/oracle-db-agent-sdk

⭐ 28 · Python · UPL-1.0 · 推送 2026-12-02 · [GitHub](https://github.com/oracle/oracle-db-agent-sdk) · [官网](https://docs.oracle.com/en/database/oracle/oracle-database/26/odbae/oracle-ai-database-agent-engine/overview.html) · 组织维护

**供开发者在 Oracle AI 数据库中构建与运行 AI agent 的 Python SDK**

面向 Python 开发者的 SDK，用于定义 agent 行为、选择工具并组合工作流（顺序、并行、分支、有界循环），由 Oracle Database 通过应用连接执行 agent 步骤与工具调用，可将既有 PL/SQL 过程作为工具完成数据库操作。运行要求 Python 3.10–3.14、具备 DBMS_AI_AGENT 执行权限的 Oracle Database，以及数据库可访问的 LLM provider 与凭据。从 PyPI 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 AgentSpec 在 Python 中定义 agent 与工作流步骤
- 内置顺序、并行、分支与有界循环工作流模式
- 将 PL/SQL 过程作为工具在数据库内执行
- execute() 返回并保留数据库响应结构

## 适用场景

- 用 PL/SQL 工具查询订单并由 LLM 生成客户可读说明
- 医疗、政策、欺诈审查作为并行分支处理理赔
- 对工单分类并路由到计费/安全/技术支持分支
- 文档反复评审循环直至完成或达迭代上限

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Define agent behavior, choose tools, and connect steps through a simple Python
> L19: - **Execute workflows inside Oracle Database.** Let the database run your
> L25: Define agents and workflows in Python. The SDK uses AgentSpec to describe agents

## 星数曲线

```mermaid
xychart-beta
    title "oracle/oracle-db-agent-sdk 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 6 --> 30
    line [8, 28]
```

2026-12-03 8 → 2026-12-09 28（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6736f3c8ce04` · [字段定义](../../DATASET.md)*
