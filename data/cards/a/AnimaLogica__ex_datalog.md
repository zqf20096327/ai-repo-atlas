# AnimaLogica/ex_datalog

⭐ 33 · Elixir · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AnimaLogica/ex_datalog) · 个人维护

**Elixir 逻辑推理库：规则推导、溯源与分层取反**

用 Elixir 实现的 Datalog 引擎，采用自底向上的半朴素不动点求值，提供声明式 Schema DSL 与低层 Builder API 两套编程接口；规则编译为中间表示后由可插拔存储后端（Map/ETS）求值，支持递归规则、分层否定、聚合、算术与类型约束、magic sets 实验策略；可记录每个事实的推导来源，并通过 :telemetry 事件暴露求值生命周期；文档将其定位为可为 LLM 提供知识层的组件。经 Hex.pm 以 mix 依赖方式分发。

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

- 半朴素不动点求值，支持递归规则与分层否定
- 推导溯源：explain: true 记录每个事实的来源与依据
- 可插拔存储后端 Map/ETS，输出确定性可复现
- 聚合、约束、参数化查询与查询计划 explain_plan

## 适用场景

- 在 Elixir 应用里做递归图遍历与依赖分析
- 实现 RBAC/授权等规则系统并追踪每条结论的出处
- 为知识图谱类应用提供派生知识的推理层

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: ExDatalog implements bottom-up Datalog evaluation using semi-naive fixpoint
> L17: and how Datalog can serve as a knowledge layer for LLMs.
> L49: - **Provenance / derivation explain** (`explain: true`)

## 星数曲线

```mermaid
xychart-beta
    title "AnimaLogica/ex_datalog 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-03 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6569e233eb36` · [字段定义](../../DATASET.md)*
