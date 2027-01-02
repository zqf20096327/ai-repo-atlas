# dogaanismail/multi-agents-in-fintech-regulatory-compliance

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dogaanismail/multi-agents-in-fintech-regulatory-compliance) · 个人维护

**事件驱动数字银行平台，用多智能体强化学习检测洗钱**

由利物浦大学 AI 硕士项目构建的事件驱动数字银行后端与 AML 合规引擎：10 个 Java 微服务（Axon Framework 实现 CQRS 与事件溯源）构成模拟银行环境，3 个 Python ML agent（XGBoost/CatBoost）分别分析交易模式、客户风险与网络拓扑，由 MADDPG 编排器（CTDE 架构，三 Actor + 共享 Critic）整合为单一可审计决策，TreeSHAP 与 Integrated Gradients 提供双层归因。全部通过 Kafka/Avro 通信，共 22 个 Docker 容器，配 React 后台供合规人员复核并将反馈回灌奖励函数。在 10,000 笔合成支付上评估，系统召回 97.3%，精度 11%（设计取向）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 3 个专门化 ML agent + MADDPG 编排器的协作检测架构
- TreeSHAP 与 Integrated Gradients 双层决策归因
- 合规官审批/覆写作为三级奖励函数回灌训练
- 300K+ 不可变领域事件的零篡改审计轨迹

## 适用场景

- 模拟实时支付反洗钱监测与合规决策
- 研究多智能体强化学习在合规场景的协作机制
- 为合规官提供带 SHAP 归因的复核后台
- 验证事件溯源+CQRS 架构下的可审计 AI 工作流

## 场景标签

`多智能体` `强化学习` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L11: This platform is a comprehensive **AI-Native Digital Banking Backend and Core Engine** built from scratch to addres
> L13: This project replaces legacy rule engines with an intelligent core workflow: a fully functional, event-driven banki
> L47: Three specialised agents each analyse fraud from a different dimension:

## 星数曲线

```mermaid
xychart-beta
    title "dogaanismail/multi-agents-in-fintech-regulatory-compliance 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `34493a6d00bf` · [字段定义](../../DATASET.md)*
