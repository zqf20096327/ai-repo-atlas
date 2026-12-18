# JamesLeCuirot/ai-approach-controller

⭐ 4 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JamesLeCuirot/ai-approach-controller) · [官网](https://www.lecuirot.je/projects/approach-controller/) · 个人维护

**伦敦盖特威克机场 AI 进近管制开放基准：模拟器+真实航班回放评分**

面向伦敦盖特威克（EGKK）的进近管制开放基准：模拟进近雷达回放 adsb.lol 接收网记录的真实到场航班（106 天、37,086 架次，30 天留作测试），在 NOAA GFS 当小时真实风场中飞行，按与真实管制员相同的口径评分（每架次用时、间隔丢失、复飞次数）。内置固定安全检查拦截违反间隔/最低高度的指令；自带 AI 管制员作为首个参赛者，当前为规划器加前瞻式控制，支持影子模式接实时 ADS-B 流。规划阶段从速度控制扩展到全向引导、等待、复飞等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回放 106 天真实盖特威克到场航迹，与真实管制员同口径评分
- 模拟飞行员按真实下降率/转速建模，数据来自 5,965 次真实下降
- 固定安全检查拦截违反间隔、最低高度或 RMA 边界的指令
- 影子模式通过 adsb.lol/adsb.fi 实时数据流在真实交通上运行

## 适用场景

- 训练并评测进近管制 AI（强化学习/规则控制器）
- 在真实航迹与风场中复现任意历史小时的管制场景
- 将自研管制算法与真实管制员、规则基线对比

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: An open benchmark for AI approach control at London Gatwick (EGKK): a simulated approach radar that replays real arr
> L5: **End goal:** an open benchmark for AI approach control at a real, busy airport, starting with Gatwick, with our AI 
> L9: ## Status, November 2026

## 星数曲线

```mermaid
xychart-beta
    title "JamesLeCuirot/ai-approach-controller 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `258bd66a720d` · [字段定义](../../DATASET.md)*
