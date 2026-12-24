# fex-leocadio/datastack

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/fex-leocadio/datastack) · 个人维护

**给 Claude Code 增加只读数据分析技能，回答业务问题**

安装到 Claude Code 的一组技能（skills）与 hook：用户用自然语言提出业务问题，工具通过只读检查连接数据库，回答数字、所用定义及会改变该数字的其他读法；提供 Metric Lock 机制把批准的指标定义固定到项目文件供后续会话沿用。当前支持 Supabase（经只读 MCP）与 Postgres（psql），Snowflake/BigQuery 等为计划项。README 公布了预注册评测结果并承认样本小、仅测一个模型与虚构数据库。安装方式为 git clone 到 ~/.claude/skills 并运行 ./setup。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读锁与 hook：拒绝读取 .env 等敏感文件
- Metric Lock 将指标定义固定为可提交的项目文件
- 经 Supabase MCP 只读模式或 psql 连接 Postgres
- 公开预注册评测与全部 caveats

## 适用场景

- 不会 SQL 的业务人员向数据库提问
- 固定常用指标定义避免每次口径漂移
- 限制编码 agent 只能只读访问生产数据库

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A data team inside your coding agent.** Ask a business question in plain words. dataStack connects to your databas
> L5: Built for every data stack. **Today:** Supabase and Postgres, in Claude Code. **Planned:** Snowflake, BigQuery, Data
> L14: Install dataStack: clone https://github.com/fex-leocadio/datastack (branch stable) into ~/.claude/skills/datastack,

## 星数曲线

```mermaid
xychart-beta
    title "fex-leocadio/datastack 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `88f6a8cd4333` · [字段定义](../../DATASET.md)*
