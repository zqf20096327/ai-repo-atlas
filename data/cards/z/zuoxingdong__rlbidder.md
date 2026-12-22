# zuoxingdong/rlbidder

⭐ 10 · Python · MIT · 推送 2026-04-17 · [GitHub](https://github.com/zuoxingdong/rlbidder) · 个人维护

**为广告拍卖场景训练与部署强化学习自动出价 agent 的库**

rlbidder 是面向在线广告拍卖的强化学习自动出价库，覆盖离线 RL 全流程：基于 Polars（Rust 引擎）的数据处理管道、IQL/CQL/DT/GAVE/GAS/QGA/CBD 等算法与 PID、BudgetPacer 控制基线、多进程并行拍卖仿真评估与 Plotly 交互式仪表盘。训练基于 PyTorch Lightning 与 Trackio 实验跟踪。面向研究离线 RL 算法的研究者，以及部署前对比经典基线的 AdTech 从业者。要求 Python 3.11+、PyTorch 2.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 RL 全流程：数据处理→训练（IQL/CQL/DT/GAVE/GAS/QGA/CBD）→并行评估
- Rust 引擎的 Polars Lazy 流式数据处理，支持 100GB+ 拍卖日志
- 多进程多种子轮转评估，遵循 RLiable 统计基准方法
- Plotly 交互式仪表盘：市场份额（HHI/Gini）、预算 pacing、campaign 监控

## 适用场景

- 在真实拍卖数据上实验离线 RL 出价算法并做统计基准
- 生产部署前将 RL agent 与 PID/BudgetPacer 基线对比
- 监控投放 campaign 的预算消耗与市场结构指标

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Reinforcement learning auto-bidding library
> L24: `rlbidder` is a comprehensive toolkit for training and deploying reinforcement learning agents in online advertisin
> L35: **Researchers** looking to experiment with SOTA offline RL algorithms (IQL, CQL, DT, GAVE, GAS, QGA, CBD) on realis

## 星数曲线

```mermaid
xychart-beta
    title "zuoxingdong/rlbidder 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9db94ee70203` · [字段定义](../../DATASET.md)*
