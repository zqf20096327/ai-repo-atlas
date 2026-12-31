# Skismail57/UPI_Fraud_Detection_Using_Machine_Learning

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Skismail57/UPI_Fraud_Detection_Using_Machine_Learning) · 个人维护

**面向 UPI 支付的实时欺诈风险评分与分析师控制台**

实时风险引擎：在每笔 UPI 支付完成前生成 0–100 风险分并映射为放行/警告/二次验证/冻结/拦截五级动作，且生成可读的决策理由。检测层组合监督模型（LightGBM/逻辑回归）、无监督异常检测（Isolation Forest）、网络图信号与规则层，用 SHAP 解释单笔交易。含分析师控制台（Next.js）与 FastAPI 后端，提供案例管理、漂移监控、欺诈场景生成器。训练与演示均基于合成数据，README 明确列出该限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LightGBM/异常检测/图信号/规则层四路加权合成风险分（0.60/0.15/0.15/0.10）
- SHAP TreeExplainer 生成逐笔交易解释
- 保留未见欺诈类型（qr_scam）做 held-out 召回评测
- 支持 SQLite 默认存储，经环境变量切换 Kafka/PostgreSQL

## 适用场景

- 在合成/模拟流上学习实时支付风控系统设计
- 分析可疑交易并在控制台管理告警与案例
- 演练 SIM-swap、 QR 诈骗、骡马账户等欺诈场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **A real-time risk engine that scores every UPI payment *before the money moves*, then approves, warns, steps up, ho
> L18: 2. combines a **supervised model**, an **unsupervised anomaly detector**, **network/graph** signals and a **transpa
> L47: - **Real-time risk scoring** — a 0–100 score and an action for every payment.

## 星数曲线

```mermaid
xychart-beta
    title "Skismail57/UPI_Fraud_Detection_Using_Machine_Learning 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-31"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-31 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `59bbf7046651` · [字段定义](../../DATASET.md)*
