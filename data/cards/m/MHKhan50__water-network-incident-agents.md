# MHKhan50/water-network-incident-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/water-network-incident-agents) · 个人维护

**城市供水管网事件处置的多智能体决策支持模拟器**

AquaSentinel 是面向供水管网事件（漏水、水压损失、污染警报、传感器异常）的多智能体决策支持研究原型。六个 Agent 分工完成事件录入去重、基于损失/人口影响/关键站点/时效/证据置信度的透明紧迫性评分、证据置信评估、技能匹配班组派工规划、公平与安全审计，每个动作都要求人工审批；污染警报和低置信报告阻止自动派工。可导出机器可读的基准报告。附带在 BattLEDIM 真实 SCADA 数据上的漏水检测研究（统计检测器与机会控制对照）。所有数据为合成数据，无实时集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六 Agent 工作流：录入去重→风险排序→证据置信→派工规划→公平/安全审计→强制人工审核门
- 基于损失、人口影响、关键站点、时效与证据置信度的透明启发式评分
- 导出机器可读的基准报告
- BattLEDIM 真实 SCADA 数据上的漏水检测研究，含机会控制与敏感性分析

## 适用场景

- 研究稀缺班组容量下的多智能体协调与公平性约束
- 对合成管网事件报告做透明的紧迫性分级与人工审核流程实验
- 在真实 SCADA 基准数据上评估漏水检测基线方法

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A multi-agent decision-support simulator for equitable urban water-network incident response.**
> L15: - Scores urgency using a transparent heuristic over loss, population impact, critical sites, recency, and evidence 
> L21: ## Six-agent workflow

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/water-network-incident-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90f7af81774e` · [字段定义](../../DATASET.md)*
