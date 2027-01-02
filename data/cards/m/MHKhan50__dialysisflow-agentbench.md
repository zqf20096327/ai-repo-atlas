# MHKhan50/dialysisflow-agentbench

⭐ 10 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/dialysisflow-agentbench) · 个人维护

**面向医疗调度研究者的透析服务中断多智能体基准（1,200 场景）**

研究型基准：以种子驱动生成 1,200 个合成透析网络场景（4–6 个接收单元、椅子占用率、共享运输车队等参数化设定），在单元关闭后评估 9 种患者重置策略——包括集中贪心、独立/配额/协调智能体策略及精确 MILP 最优解，输出安置率、队列差距、负担均值与可行性等指标及 95% bootstrap 区间。附带 LaTeX 论文、敏感性分析结果与 MIT 代码。当前智能体为规则实现，语言模型智能体计划于 0.3 版加入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1,200 个种子化合成场景：3 级稀缺度 × 2 种关闭严重度 × 200 种子
- 9 种策略含两种精确 MILP 最优解（SciPy/HiGHS）
- 完整结果表、逐场景数据与运输敏感性扫描（车队规模/运输需求比例）
- 代码 MIT、数据 CC BY 4.0，并附 Zenodo DOI 与 Hugging Face 数据集

## 适用场景

- 研究分散式多智能体调度与集中规划者的差距
- 评估协调机制（共享账本）对运输车队冲突的作用
- 为调度算法对比公平性指标（弱势队列安置率）提供基线

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Re-placing displaced dialysis patients after a unit closure: independent unit agents, coordinated agents and an ex
> L10: > Research benchmark on **synthetic operational data only**. It models chairs, shifts, travel time and a shared tra
> L101: - Unit agents are rule-based. Language-model unit agents that read the ledger and make offers are planned for vers

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/dialysisflow-agentbench 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9498159c3bdb` · [字段定义](../../DATASET.md)*
