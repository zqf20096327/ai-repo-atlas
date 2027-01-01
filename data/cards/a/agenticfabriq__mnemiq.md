# agenticfabriq/mnemiq

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agenticfabriq/mnemiq) · [官网](https://www.agenticfabriq.com/mnemiq) · 组织维护

**可调优、可评测的开源 text-to-SQL 引擎，跑在你自己的数据库上**

Apache-2.0 的 text-to-SQL 引擎，在用户自有环境内对数据库回答自然语言问题。模型仅负责提出查询，外层是确定性流程：只读校验、权限过滤、方言编译、EXPLAIN 验证、行/列策略改写，未通过则给出带原因的拒绝而非似是而非的数字。管线关键环节（选哪个模型、检索多少 schema、拒绝阈值等）以设置暴露，可用 mnemiq sweep 在自有问题上测出 profile；内置评测工具按返回数据而非 SQL 字符串判分，将答对、拒绝、答错分列报告。语义增强分 Tier 0-2，定义可由人工认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只提查询，确定性层负责只读校验、权限、EXPLAIN 与策略改写
- 管线各环节（模型、检索量、拒绝阈值、行列策略）以设置与 profile 暴露
- 内置评测工具按数据结果判分，区分答对/拒绝/答错三个数字
- 语义增强三级分档，代码取义必须有出处（数据/标准词表/人工字典）

## 适用场景

- 让业务人员用自然语言查询公司数据库
- 在自有 schema 上调优并量化 text-to-SQL 的准确率与拒绝率
- 带行列级访问策略的受控数据问答部署

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source engine that answers natural-language questions over your database, built so that
> L39: mnemiq is built to make both halves answerable. It is Apache-2.0, runs inside your own environment
> L46: mnemiq separates writing SQL from deciding to run it. A model proposes a query. A deterministic

## 星数曲线

```mermaid
xychart-beta
    title "agenticfabriq/mnemiq 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 81 --> 89
    line [82, 83, 82, 83, 84, 85, 86, 87, 88, 88]
```

2026-12-03 82 → 2027-01-01 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `43762e6e7d56` · [字段定义](../../DATASET.md)*
