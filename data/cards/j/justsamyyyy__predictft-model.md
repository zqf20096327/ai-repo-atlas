# justsamyyyy/predictft-model

⭐ 3 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/justsamyyyy/predictft-model) · [官网](https://predictft.com) · 个人维护

**预测云顶之弈对局胜负、存活与伤害的神经网络库**

PredicTFT 是一个 JAX 编写的 Transformer 模型（560 万参数），输入双方棋盘（英雄、星级、装备、站位），输出各方胜率、存活单位数、玩家伤害、战斗时长及每个单位的伤害/击杀。模型在 430 万场模拟的 Set 18 对局上训练，可在 CPU 上以约 10ms/棋盘运行，无需 GPU。以 Python 包提供，支持批量预测与命令行调用。仅覆盖 Set 18 patch 18.6，未建模商店、经济与强化符文选择，许可证为 CC BY-NC 4.0（非商业）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Transformer 架构按六边形距离加注注意力偏置，使站位影响预测
- 输出为 32 个加权战斗场景的混合，全部结果数字为其平均
- 测试棋盘胜方判断准确率 92.2%，概率校准误差 0.02
- CPU 运行约 10ms/棋盘，无需 GPU

## 适用场景

- 预测某场云顶之弈对战的胜率与存活结果
- 为单个单位穷举前排站位找到最优位置
- 本地批量模拟分析多组棋盘对阵

## 场景标签

 · 领域:游戏/机器学习预测

## 证据(README 行号)

> L3: PredicTFT predicts the result of a Teamfight Tactics (TFT) fight from the two boards: the win chance of each side, h
> L83: 5.6 million parameters, written in JAX and shipped as a serialized JAX program with its weights (`predictft/data/`)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2530ce615f43` · [字段定义](../../DATASET.md)*
