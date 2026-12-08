# maxpumperla/ScalphaGoZero

⭐ 156 · Scala · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/maxpumperla/ScalphaGoZero) · 个人维护

**Scala 实现的 AlphaGo Zero 自我对弈训练引擎**

用 Scala 独立实现 DeepMind 的 AlphaGo Zero 方法论：Dual ResNet 策略/价值网络（经 Storch/LibTorch 后端）、MCTS 自我对弈、经验收集与训练闭环。提供 sbt 运行入口、GTP 协议接口（可接入 Sabaki 等 Go 图形界面）、基准测试脚本与过夜 9×9 训练脚本。要求 Temurin/OpenJDK 21，Windows/Linux 可通过编译开关启用 CUDA。定位为展示 JVM 生态运行复杂机器学习系统的工程示范。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AlphaGo Zero 方法论：MCTS、Dirichlet 噪声、温度采样与自我博弈训练
- Dual ResNet 策略/价值模型，Storch (LibTorch) 运行时后端
- GTP 协议支持，可接入 Sabaki 等 Go GUI 作为引擎
- 内置基准测试框架与 9×9 过夜分块训练脚本

## 适用场景

- 在 JVM/Scala 环境中运行 AlphaGo Zero 风格的自我博弈训练
- 将围棋引擎接入 Sabaki 与人对弈
- 在小棋盘上复现并测量训练吞吐与棋力基线

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: ScalphaGoZero is an independent implementation of DeepMind's AlphaGo Zero in Scala.
> L7: ScalphaGoZero is mainly an engineering effort to demonstrate how complex and successful systems
> L129: The only runtime backend is **Storch** (`*.storch` checkpoints under `models/`).

## 星数曲线

```mermaid
xychart-beta
    title "maxpumperla/ScalphaGoZero 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-03 156 → 2026-12-08 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `81cc75e87f70` · [字段定义](../../DATASET.md)*
