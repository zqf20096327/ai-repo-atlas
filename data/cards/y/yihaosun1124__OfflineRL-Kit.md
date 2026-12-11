# yihaosun1124/OfflineRL-Kit

⭐ 398 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yihaosun1124/OfflineRL-Kit) · 个人维护

**面向研究者的 PyTorch 离线强化学习算法库**

基于纯 PyTorch 的离线强化学习库，面向研究人员，提供 model-free（CQL、TD3+BC、IQL、EDAC 等）与 model-based（MOPO、MOReL、COMBO、RAMBO 等）算法实现，附 D4RL 基准环境上的四种子基准结果。内置基于 Ray 的并行调参、支持 txt/csv/tfevents/json 多格式的日志系统与绘图脚本。组件化结构便于以少量代码构建新算法；使用需先安装 MuJoCo 引擎与 D4RL 数据集环境。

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

- 实现 11 种离线 RL 算法，覆盖 model-free 与 model-based 两类
- 基于 Ray 的并行超参数调参支持
- 日志系统支持 txt/csv/tensorboard/json 多种记录格式
- 提供 D4RL 基准上 4 seeds 的基准测试结果

## 适用场景

- 复现或对比离线 RL 算法在 MuJoCo 任务上的表现
- 基于库内组件快速搭建自己的离线 RL 算法
- 用 Ray 并行调参并管理强化学习实验日志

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
    x-axis ["2026-11-12", "2026-11-19", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 392 --> 399
    line [393, 394, 395, 396, 398, 398]
```

2026-11-12 393 → 2026-12-11 398（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e0e4c2f5acca` · [字段定义](../../DATASET.md)*
