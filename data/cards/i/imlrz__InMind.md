# imlrz/InMind

⭐ 20 · Python · CC-BY-4.0 · 推送 2026-12-09 · [GitHub](https://github.com/imlrz/InMind) · 组织维护

**评测长期记忆 agent 隐式关联盲区的 125 任务基准**

InMind 是一个 125 任务的英文基准数据集，用于检验长期记忆 agent 能否在查询与已存用户事实仅通过世界知识间接关联时正确应用该事实。每个任务由一条合成个人事实配对直接召回查询与语义距离较远的应用查询，形成四种测量（朴素召回、上下文对照、目标召回、应用）以区分存储、检索路由、推理与端到端失败。数据为 JSON Lines 并附 JSON Schema，仓库提供固定 LongMemEval-s 背景轨迹、中位注入流程、判分提示词、校验脚本与面向编码 agent 的技能清单。基准规模较小、以诊断为目的，用户事实全部为合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 125 个任务覆盖 10 个领域，配对直接/间接查询分离失败原因
- 提供固定的 LongMemEval-s 背景轨迹与中位注入构建工具
- 四段式基准版本规范指明何种变更需重建记忆或重打分
- 附带 SKILL.md 供编码 agent 执行评测清单

## 适用场景

- 评测自研记忆系统在间接关联查询下的表现
- 区分记忆系统的存储失败与检索路由失败
- 作为向量、图、agentic、混合记忆系统的对照评测集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: InMind is a 125-task benchmark for evaluating whether long-term-memory agents can apply a previously stated user fac
> L44: |Tasks|125|
> L94: The repository includes the fixed LongMemEval-s background trace used in the paper, the canonical middle-injection 

## 星数曲线

```mermaid
xychart-beta
    title "imlrz/InMind 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-03 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `12ef885f075b` · [字段定义](../../DATASET.md)*
