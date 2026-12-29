# tatopenn-cell/Dense-Armor

⭐ 13 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/tatopenn-cell/Dense-Armor) · [官网](https://tatopenn-cell.github.io/Dense-Armor/) · 个人维护

**面向流式数据的在线/深度学习原语工具库**

Python 编写的低层学习工具库，按在线学习、深度学习、批式机器学习三层组织算法原语：线性模型、决策树与森林、漂移与异常检测、时间序列（AR/VAR/Kalman/GARCH）、持续学习（EWC/GEM/A-GEM）、注意力与卷积模块、音频与视觉处理、机器人控制约束（速率限制、CBF）与金融 pre-trade 检查及哈希链决策日志。估计器统一遵循 learn_one/predict_one 等单样本契约，经 JAX 在 CPU 或 GPU 运行。面向逐样本处理数据流的 Python 开发者，pip 安装，含预编译窗口与树模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 learn_one/predict_one/score_one 单样本估计器契约
- 覆盖异常/漂移检测、持续学习、时间序列、金融 pre-trade 与防篡改决策日志
- 经 JAX 在 CPU 或 GPU 运行，含 ADWIN/HalfSpaceTrees 预编译版本
- 提供 scikit-learn、PyTorch、TensorFlow 桥接与 LLM bridge

## 适用场景

- 对股票、加密货币逐 tick 流做 pre-trade 风险检查与漂移监测
- 在无人机/机械臂传感器流上做执行器故障与异常检测
- 神经网络在不中断训练循环的情况下持续学习
- 对已部署 ML 模型做输入漂移检测与 NaN/尖峰清理

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L70: Dense-Armor is a low-level learning toolkit on three levels: online learning, deep learning and machine learning. E
> L54: No specific model. Any estimator that follows the same contract: `learn_one(x, y)` updates the model from one sampl

## 星数曲线

```mermaid
xychart-beta
    title "tatopenn-cell/Dense-Armor 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c3105c49013f` · [字段定义](../../DATASET.md)*
