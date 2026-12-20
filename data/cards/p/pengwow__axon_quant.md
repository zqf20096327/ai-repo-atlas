# pengwow/axon_quant

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/pengwow/axon_quant) · [官网](https://pengwow.github.io/axon_quant/) · 个人维护 · 中文 README

**面向量化开发者的 AI 原生事件驱动交易引擎**

以 Rust 为内核、Python 为接口的量化交易框架：事件驱动回测引擎（L1/L2/L3 多级撮合、Almgren-Chriss 冲击模型）、Gymnasium 标准 RL 环境、Optuna 超参优化、MLflow/WandB 实验跟踪、模型注册与部署管线。AI 部分包括 ReAct LLM 交易智能体与多智能体协作、SHAP 可解释性与模型集成。Apache-2.0 单一许可，声明仅用于研究与教育，不含投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 内核回测吞吐 >1M 事件/秒，Python 经 PyO3 暴露 Gymnasium 接口，兼容 Stable-Baselines3/Ray RLlib
- LLM 智能体基于 ReAct + 工具调用，内置下单/查询持仓工具与风险控制模式
- SHAP 特征归因、反事实解释与五类模型集成策略
- 21 个 Rust crate 覆盖回测→训练→部署完整管线

## 适用场景

- 训练和评估量化交易强化学习策略
- 搭建从回测到实盘部署的交易系统
- 用 LLM 智能体做市场分析与下单执行
- 对交易决策做 SHAP 归因与合规审计

## 场景标签

`金融量化` `强化学习` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: > An event-driven trading engine for quantitative trading and reinforcement learning. Designed from the ground up wi
> L17: - **AI First**: RL environment and backtesting engine share the same data structures, zero difference between train
> L51: - **LLM Agents**: ReAct + Tool Calling, built-in `PlaceOrder` / `QueryPortfolio` trading tools with SafetyMode risk

## 星数曲线

```mermaid
xychart-beta
    title "pengwow/axon_quant 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-06 10 → 2026-12-20 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `db2754c61400` · [字段定义](../../DATASET.md)*
