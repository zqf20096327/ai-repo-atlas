# citoverse/cito

⭐ 55 · HTML · GPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/citoverse/cito) · [官网](https://citoverse.github.io/cito/) · 组织维护

**R 用户的 DNN 训练与解释接口包**

cito 是一个 R 包，基于公式语法训练和解释深度神经网络，内置交叉验证下的超参数调优与收敛问题检测。基于原生 R 的 torch 框架实现，无需 Python 安装。支持 CPU、GPU 和 macOS GPU 训练，提供变量重要性、部分依赖图、累积局部效应图等可解释 AI 指标，并可为指标和预测输出置信区间与 p 值。支持 CNN（图像/数组/raster 窗口）、多模态网络及自定义损失函数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公式语法拟合 DNN，交叉验证超参数调优
- xAI 指标（变量重要性、ALE、PDP）可附置信区间与 p 值
- 基于原生 R 的 torch，无需 Python 或 API
- 支持 cnn()、多模态 mmn() 与自定义 torch 损失函数

## 适用场景

- 用公式接口在 R 中训练神经网络做回归/分类预测
- 对训练好的 DNN 做变量重要性与效应解释
- 图像或栅格数据的卷积网络建模
- 表格与图像多数据流融合建模

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L12: The ‘cito’ package provides a user-friendly interface for training and
> L22: is computationally efficient because it is based on the deep learning

## 星数曲线

```mermaid
xychart-beta
    title "citoverse/cito 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-11-07 55 → 2026-12-07 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c550ffcc0f5e` · [字段定义](../../DATASET.md)*
