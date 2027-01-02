# MHKhan50/microgrid-resilience-agents

⭐ 9 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/MHKhan50/microgrid-resilience-agents) · 个人维护

**社区微电网韧性决策支持的多 agent 研究原型**

GridWeave 是本地优先的多 agent 决策支持原型：六个可审计 agent 依次执行遥测校验、净负荷计算、服务站点排序、发电分配提案、公平性审查与安全门控，输出待人工批准的提案而非自动控制动作。捆绑合成的冬季傍晚场景（五个虚构站点），输出含透明加权排序、每站点分配与 agent 轨迹。附带的 load_study 用 UCI 家庭用电数据比较季节朴素、岭回归与梯度提升预测器对备用容量不足风险的影响。仅限研究用途，不连接真实电网数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个可审计 agent：遥测校验→负荷预测→站点排序→分配提案→公平审查→安全门控
- 输出 agent_trace 与 safety_flags，任何安全标志会阻断提案
- 强制人工批准设计，输出 BLOCKED 或 AWAITING_HUMAN_APPROVAL
- load_study 用 UCI 用电数据评估分位数预测对备用容量充足性的影响

## 适用场景

- 研究多 agent 决策支持流程的可审计设计
- 比较不同负荷预测方法对微电网备用容量不足风险的影响
- 教学演示带安全门控与人工批准的分配提案流程

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Local-first multi-agent decision-support prototype for community microgrid resilience.**
> L11: GridWeave models a constrained winter-evening microgrid scenario and coordinates six auditable agents to validate t
> L35: Telemetry -> Forecast -> Criticality ranking -> Dispatch proposal -> Equity review -> Safety audit

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/microgrid-resilience-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `538cac561fa1` · [字段定义](../../DATASET.md)*
