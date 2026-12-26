# zoli333/Weight-Normalization

⭐ 26 · Python · 推送 2026-12-02 · [GitHub](https://github.com/zoli333/Weight-Normalization) · 个人维护

**复现 Weight Normalization 论文 CIFAR-10 实验的 PyTorch 实现**

对 Salimans & Kingma (2016) Weight Normalization 论文的 PyTorch 复现：实现 WNConv2d 参数化（w = g·v/||v||）、数据依赖初始化、mean-only batch norm 及多种基线模式，按论文协议在 CIFAR-10 上训练并报告结果（WN+mean-only BN 平均准确率 92.29%，与论文误差 7.31%/7.71% 接近）。含 ZCA 白化、确定性种子设置、测试脚本与结果绘图，单次训练约 1.7-2 小时（Kaggle GPU）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WNConv2d 参数化与数据依赖初始化（单批 500 张图估计 g/b）
- 5 种模式对比：wn_mobn / wn / bn / none_fixg / none
- ZCA 白化与 Lasagne 风格 Adam（可选）复现官方代码细节
- 确定性训练：种子化数据顺序与初始化，确定性 cuDNN

## 适用场景

- 研究 Weight Normalization 的实现细节与复现协议
- 在 CIFAR-10 上对比 WN/BN 等归一化方式的训练效果
- 获取可复现的论文实验基线代码

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: PyTorch implementation of Weight Normalization: A Simple Reparameterization to Accelerate Training of Deep Neural Ne
> L44: |WN + mean-only BN|92.20%|92.39%|92.29%|7.71%|7.31%|

## 星数曲线

```mermaid
xychart-beta
    title "zoli333/Weight-Normalization 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `db317e5cf62f` · [字段定义](../../DATASET.md)*
