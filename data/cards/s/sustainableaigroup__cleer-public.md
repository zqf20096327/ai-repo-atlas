# sustainableaigroup/cleer-public

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sustainableaigroup/cleer-public) · [官网](https://cleerdash.sustainableaigroup.com/) · 组织维护

**估算 AI 推理能耗与碳排放的公开数据仪表盘**

Sustainable AI Group 维护的 CLEER Dashboard 公开仓库，提供代码与数据，估算封闭与开放模型单次 AI 推理的能耗、碳排放与用水量。模型卡片覆盖 99 个模型（72 封闭、27 开放），支持调整 PUE、电网碳强度、冷却类型与电网区域等参数，可选计入模型开发分摊与输出长度差异。数据以 schema 版本化 CSV 发布，软件与数据采用分开的许可证。性能分数因来源版本不可比已被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 估算 99 个模型（72 封闭/27 开放）单次推理的能耗、碳与水指标
- 可调参数：PUE、电网碳强度、冷却类型、7 个电网区域
- 可选计入训练/研发分摊与 verbosity 归一化
- 数据 schema 版本化，价格数据可在发布间隙更新

## 适用场景

- 比较不同 LLM 在同等负载下的能耗与碳排放
- 按所在电网区域估算推理的碳与水足迹
- 获取已发布的价格与排放 CSV 数据做研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: Sustainable AI Group, which estimates the energy and carbon of
> L65: - Public launch of the CLEER Dashboard: 51 models (35 closed, 16 open) across chat and agentic

## 星数曲线

```mermaid
xychart-beta
    title "sustainableaigroup/cleer-public 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-10 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `28094a1ae6e0` · [字段定义](../../DATASET.md)*
