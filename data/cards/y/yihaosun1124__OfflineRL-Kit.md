# yihaosun1124/OfflineRL-Kit

⭐ 398 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/yihaosun1124/OfflineRL-Kit) · 个人维护

**面向研究者的 PyTorch 离线强化学习算法库**

基于纯 PyTorch 的离线强化学习库，收录 5 种 model-free 算法（CQL、TD3+BC、IQL、EDAC、MCQ）与 6 种 model-based 算法（MOPO、MOReL、COMBO、RAMBO、MOBILE 等），并给出 D4RL 基准上 4 seeds 的复现结果。提供组件化接口供研究者以少量代码构建新算法、基于 Ray 的并行调参，以及支持 .txt/.csv/.tfevents/.json 输出的日志系统与绘图脚本。依赖 MuJoCo 引擎与 D4RL 数据集，以源码安装方式提供。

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

- 收录 11 种 model-free 与 model-based 离线 RL 算法
- 提供 D4RL 基准 4 seeds 复现结果与详细训练日志
- 基于 Ray 的并行调参支持
- 支持 tensorboard 可视化的多格式日志系统

## 适用场景

- 在 MuJoCo/D4RL 环境中训练和评估离线 RL 算法
- 基于库内组件快速实现新的离线 RL 算法
- 用 Ray 并行调参与管理实验日志

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: OfflineRL-Kit is an offline reinforcement learning library based on pure PyTorch. This library has some features whi
> L8: - State-of-the-art offline RL algorithms, including model-free and model-based approaches
> L10: - Support parallel tuning, very convenient for researchers

## 星数曲线

```mermaid
xychart-beta
    title "yihaosun1124/OfflineRL-Kit 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15"]
    y-axis "stars" 392 --> 399
    line [393, 394, 395, 396, 398, 398]
```

2026-11-16 393 → 2026-12-15 398（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `258eeafa3217` · [字段定义](../../DATASET.md)*
