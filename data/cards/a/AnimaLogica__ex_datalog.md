# AnimaLogica/ex_datalog

⭐ 30 · Elixir · MIT · 推送 2026-12-09 · [GitHub](https://github.com/AnimaLogica/ex_datalog) · 个人维护

**Elixir 纯实现 Datalog 引擎：递归规则推理与溯源**

以 Elixir 库形式提供的 Datalog 引擎，采用自底向上半朴素不动点求值。程序通过声明式 Builder API 或 Ecto 风格的 Schema DSL 构建，编译为引擎中立 IR，由可插拔存储后端（Map/ETS）求值；支持分层否定、递归规则、约束、聚合、BEAM 回调谓词、magic sets 实验特性、每条事实的溯源解释与 telemetry 事件。面向需要在 BEAM 上做规则推理、图遍历与派生知识计算的 Elixir 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 半朴素不动点求值与分层否定
- 溯源/explain 记录每条事实的推导依据
- 可插拔存储后端（Map/ETS）并保证结果确定一致
- Schema DSL 与 Builder API 两种构建方式

## 适用场景

- 在 Elixir 项目中做递归查询与图遍历
- 构建规则型授权（RBAC）或依赖分析系统
- 为派生事实提供可解释的推导链

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: ExDatalog implements bottom-up Datalog evaluation using semi-naive fixpoint
> L17: and how Datalog can serve as a knowledge layer for LLMs.
> L32: It continues to influence modern databases, compilers, static analysis tools, knowledge graphs, authorization syste

## 星数曲线

```mermaid
xychart-beta
    title "AnimaLogica/ex_datalog 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-05", "2026-12-21"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-22 28 → 2026-12-21 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ddad231b6f5b` · [字段定义](../../DATASET.md)*
