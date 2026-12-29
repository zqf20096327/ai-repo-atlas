# flyersworder/agentic-data-contracts

⭐ 15 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/flyersworder/agentic-data-contracts) · [官网](https://pypi.org/project/agentic-data-contracts/) · 个人维护

**为 AI agent 提供基于 YAML 数据契约的治理化 SQL 查询工具库**

以 YAML 编写数据契约，向 AI agent 提供业务域、指标定义与治理规则；agent 写出的 SQL 在执行前经 sqlglot 静态校验（禁止 SELECT *、缺租户过滤、无界扫描等），并支持 EXPLAIN 预演、按调用方的行列级访问控制、每会话成本/重试/行数/token 预算。工具为普通 async 函数，可接入 Claude Agent SDK、LangChain/deepagents、Pydantic AI 或无框架路径；指标可从 dbt、Cube、Apache Ossie 或内联 YAML 读取。Python 3.12+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 查询前静态校验加可选 EXPLAIN dry-run 拦截违规 SQL
- 按调用方（principal）的表/列/过滤值访问控制，fail-closed
- 每会话成本、重试、行数、token 预算与墙钟时限
- 指标优先的域归属建模，契约与语义文件通过反向查找防漂移

## 适用场景

- 为团队数据仓库构建受治理的 Text-to-SQL 分析机器人
- 多用户 bot 场景下按身份限制可查询的表与列
- 在 CI 中校验已认证答案与契约是否随 schema 变更漂移

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: - **Framework-agnostic** — plain-function tools for the Claude Agent SDK, LangChain/deepagents, Pydantic AI, or no 
> L60: **Works with:** any Python agent framework — first-class helpers for the Claude Agent SDK, LangChain / deepagents, 

## 星数曲线

```mermaid
xychart-beta
    title "flyersworder/agentic-data-contracts 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-06", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e617fe616b48` · [字段定义](../../DATASET.md)*
