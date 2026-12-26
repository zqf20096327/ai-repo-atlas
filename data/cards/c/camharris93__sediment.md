# camharris93/sediment

⭐ 14 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/camharris93/sediment) · 个人维护

**面向分析工程师的离线数据栈框架：dbt+DuckDB+分层校验的 NL→SQL**

将任意表格数据集接入完整的现代数据栈流程（摄取→仓库→转换→测试→文档→可视化），以 dbt+DuckDB 为确定性核心，AI 只出现在构建、编排、消费三个环节。NL→SQL 问答经 L1–L7 分层校验（静态检查、EXPLAIN 干跑、只读执行、结果合理性检查）后才运行，每个数字可溯源到 SQL；未通过校验的查询透明失败。核心流程无需 API key 可离线运行，AI 层需 Anthropic key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性转换核心：raw→staging→marts 为受版本控制、带测试的 dbt SQL，AI 不在运行时重生成 SQL
- L1–L7 分层校验的 NL→SQL agent，含 sqlglot 静态检查与 DuckDB EXPLAIN 干跑、有界自纠错循环
- AI 分层：构建期脚手架建议、编排失败解释与行数漂移告警、聊天建模型、AI 图表构建
- 一条命令离线运行核心流程（python run.py up），无云账号依赖

## 适用场景

- 把 CSV 数据集快速建成带测试和文档的 dbt 分析管线
- 用自然语言查询本地数据并获得可溯源、经校验的 SQL 答案
- 将聊天中验证过的查询固化为可复用的 dbt 模型与仪表盘图表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L31: In the dashboard, the Ask tab takes a plain-English question, grounds it in the live schema, generates DuckDB SQL, 
> L42: > **Deterministic core, AI at the edges.**
> L193: 3. **Consumption layer** (`engine/query/`) — a **trust-first, layered NL→SQL agent**

## 星数曲线

```mermaid
xychart-beta
    title "camharris93/sediment 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 15
    line [10, 14, 14]
```

2026-12-20 10 → 2026-12-26 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c36794ceca01` · [字段定义](../../DATASET.md)*
