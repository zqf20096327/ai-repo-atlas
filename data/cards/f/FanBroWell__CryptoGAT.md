# FanBroWell/CryptoGAT

⭐ 10 · Python · MIT · 推送 2026-07-11 · [GitHub](https://github.com/FanBroWell/CryptoGAT) · [官网](https://ypeng.online/) · 个人维护

**面向研究者的加密货币预测图注意力网络论文官方实现**

论文 CryptoGAT 的官方代码实现：提供 GAT 与 FGAT（结合 Indicator 混合机制的变体）两个模型，处理图结构化的加密货币市场数据，输出预测并按 MSE、IC、ICIR、Prec@10、Sharpe 五项指标评估。附数据预处理脚本、模型训练命令及发布在 Hugging Face Hub 的 Crypto 1D 数据集。面向量化金融与深度学习研究者，用于复现论文实验与作为对比基线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GAT 与 FGAT 两个模型变体的官方实现
- 数据预处理脚本生成 .pkl/.npy 文件
- 五个评估指标：MSE/IC/ICIR/Prec@10/Sharpe
- 数据集发布于 Hugging Face Hub

## 适用场景

- 复现论文中的加密货币预测实验
- 将 GAT 模型作为时序预测研究的对比基线
- 获取并预处理 Crypto 1D 数据集用于图模型训练

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **Official implementation of CryptoGAT, a lightweight Graph Attention Network for cryptocurrency forecasting.**
> L15: We introduce a set of simple yet effective models named CryptoGAT as a new baseline for comparison. CryptoGAT uses 

## 星数曲线

```mermaid
xychart-beta
    title "FanBroWell/CryptoGAT 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4cf03667bca4` · [字段定义](../../DATASET.md)*
