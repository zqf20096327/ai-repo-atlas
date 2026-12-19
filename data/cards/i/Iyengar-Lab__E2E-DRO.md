# Iyengar-Lab/E2E-DRO

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Iyengar-Lab/E2E-DRO) · 组织维护

**给量化研究者的端到端分布鲁棒投资组合构建代码**

Iyengar 实验室发布的论文配套源码（Quantitative Finance 2023），实现预测层与分布鲁棒决策层联合训练的端到端投资组合构建系统，可从数据中学习风险容忍参数 γ 与鲁棒度 δ。v2.0 重构为模块化 Python 包 e2edro，含可微决策层、三种任务损失、滚动回测与时间序列交叉验证，依赖 uv 管理的 Python 环境，数据需 Tiingo 免费 API token。可复现论文五个实验，也可用其模块自建鲁棒组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测层+可微 DR 决策层的端到端训练，γ/δ 从数据学习
-  Hellinger/全变差/名义三种决策层，隐式微分精确梯度
- 滚动样本外回测、时间序列交叉验证与论文实验一键复现
- 批量内点求解器加速，8 核桌面 CPU 约 4 分钟完成实验 1

## 适用场景

- 复现论文的五组投资组合实验与图表
- 为自有资产池设计分布鲁棒的端到端组合模型
- 研究 decision-focused learning 中模型风险的影响

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the source code for our paper Distributionally Robust End-to-End Portfolio Construction, pu
> L8: We propose an end-to-end distributionally robust system for portfolio construction that integrates the asset return 
> L16: - PyTorch 2.x (CPU)

## 星数曲线

```mermaid
xychart-beta
    title "Iyengar-Lab/E2E-DRO 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-18 40 → 2026-12-19 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b425470433e` · [字段定义](../../DATASET.md)*
