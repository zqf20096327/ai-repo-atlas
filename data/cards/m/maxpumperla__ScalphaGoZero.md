# maxpumperla/ScalphaGoZero

⭐ 156 · Scala · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/maxpumperla/ScalphaGoZero) · 个人维护

**Scala 实现的 AlphaGo Zero：自博弈训练并经 GTP 接入围棋 GUI 对弈**

用 Scala 独立复现 DeepMind 的 AlphaGo Zero：神经网络为 Dual ResNet 策略/价值模型，运行在 Storch（LibTorch）后端上。`sbt run` 即可设置两个对手、按 AlphaGo Zero 方法自博弈模拟并用经验训练其中一方，支持保存与复用模型检查点（5×5 与 9×9）。可打包成讲 GTP 协议的 fat jar，接入 Sabaki 等围棋 GUI 作为引擎对弈。运行依赖 JDK 21；CUDA 为可选 classpath，仅限 Windows/Linux。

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

- AlphaGo Zero 方法的自博弈模拟与训练流程（sbt run 即可运行）
- Dual ResNet 策略/价值模型，运行时后端为 Storch（LibTorch）
- 提供 GTP fat jar，可作为 Sabaki 等围棋 GUI 的引擎
- 内置 benchmark 基准（smoke/A/B 配置）与过夜 9×9 训练脚本

## 适用场景

- 在 Scala/JVM 环境下复现并研究 AlphaGo Zero 的训练方法
- 把引擎接入 Sabaki 与人对弈 9×9 围棋
- 用 benchmark harness 测量训练吞吐与棋力代理指标

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: ScalphaGoZero is an independent implementation of DeepMind's AlphaGo Zero in Scala.
> L4: The neural net is a Dual ResNet policy/value model on Storch (LibTorch),
> L24: sets up two opponents, simulates games with AlphaGo Zero methodology, and trains one opponent
> L123: The only runtime backend is **Storch** (`*.storch` checkpoints under `models/`).

## 星数曲线

```mermaid
xychart-beta
    title "maxpumperla/ScalphaGoZero 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-03 156 → 2026-12-05 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9df7724d22dc` · [字段定义](../../DATASET.md)*
