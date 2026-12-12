# xcsf-dev/xcsf

⭐ 37 · C · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/xcsf-dev/xcsf) · 组织维护

**面向科研/开发者的规则型在线进化学习分类器系统库**

XCSF 是基于精度的学习分类器系统，支持在线监督学习与强化学习。它不拟合单一全局模型，而用进化算法生成一组规则种群，每条规则匹配输入空间的一个区域并用各自的简单模型（如线性回归或小型神经网络）做预测。本仓库提供 C 实现，可构建为独立二进制，也可作为带 scikit-learn 风格接口的 Python 库使用；功能与构建说明见项目 wiki。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进化算法维护规则种群，规则级划分输入空间（divide-and-conquer）
- 每条规则携带独立预测模型：线性回归或小型神经网络
- C 实现可编译为独立二进制或 Python 库
- Python 接口为 scikit-learn 风格

## 适用场景

- 对在线数据流做监督学习预测
- 基于规则的强化学习实验
- 研究进化算法与神经进化（neuroevolution）

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: XCSF is an accuracy-based learning classifier system for online supervised and reinforcement learning. Rather than 
> L12: This repository provides a C implementation that can be built as a stand-alone binary or used as a Python library w

## 星数曲线

```mermaid
xychart-beta
    title "xcsf-dev/xcsf 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-13 37 → 2026-12-12 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `edbe8befeab4` · [字段定义](../../DATASET.md)*
