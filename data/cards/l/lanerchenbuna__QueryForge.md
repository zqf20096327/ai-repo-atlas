# lanerchenbuna/QueryForge

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/lanerchenbuna/QueryForge) · 个人维护 · 中文 README

**数据分析师用自然语言生成受治理可审计 SQL 的本地平台**

QueryForge 是本地优先的 AI 数据分析平台，将业务问题转为可审计的 SQLite 只读查询。每个生成 SQL 必须通过 SQLGlot 的 AST 解析与命名策略校验后才执行；业务含义以 YAML 语义模型（实体、维度、度量、join 路径）强制约束，并按数据域隔离上下文与运行历史。提供 CLI、REST/SSE、MCP、Gateway 与 Next.js 桌面 Studio（Node 22）多种入口，输出 JSON/图表/HTML 工件。限制：默认面向本地单用户只读 SQLite 分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 强制语义层：查询默认要求已验证的 YAML 语义模型
- SQL 治理管道：AST 解析、只读单语句、策略拒绝返回结构化错误
- 角色化 agent 与确定性路由，模型不控制安全边界
- 完整运行工件：策略决策、质量证据与 Trust Trace 持久化

## 适用场景

- 用自然语言查询业务数据并保留完整审计轨迹
- 为团队建立带业务指标定义的受治理数据域
- 通过 REST API 或 MCP 把受治理的问答接入现有工具

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Turn business questions into safe, traceable SQLite queries—with a semantic layer,
> L26: QueryForge combines that workflow with natural-language-to-SQL, AST-level
> L69: |Trust the generated SQL|Parse with SQLGlot and enforce a named policy before execution|

## 星数曲线

```mermaid
xychart-beta
    title "lanerchenbuna/QueryForge 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a7a0609d279a` · [字段定义](../../DATASET.md)*
