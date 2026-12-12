# WenjieDu/PyGrinder

⭐ 72 · Python · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/WenjieDu/PyGrinder) · [官网](https://pypots.com/ecosystem/#PyGrinder) · 个人维护

**向真实数据引入缺失值的 Python 缺失模式模拟工具包**

PyGrinder 是 PyPOTS 生态中的缺失模拟层，独立发布，用于向完整数据引入缺失值以构造部分观测数据。实现 MCAR、MAR、多种 MNAR 统计机制，以及随机丢点、序列缺失、块缺失等时间结构化损坏策略；核心 API 同时接受 NumPy 数组与 PyTorch 张量，以 NaN 表示缺失值，并提供缺失率计算、掩码应用与填充等工具函数。要求 Python 3.10+，面向做模拟研究与时序基准实验的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 MCAR/MAR/MNAR 及序列缺失、块缺失等缺失模式（含 mcar_little_test 诊断）
- 核心 API 同时支持 NumPy 数组与 PyTorch 张量，缺失值用 NaN 表示
- 提供 calc_missing_rate、fill_and_get_mask 等掩码与填充工具函数
- 可独立使用，也可与 BenchPOTS、PyPOTS 组合做可复现实验

## 适用场景

- 为缺失值插补研究生成带可控缺失机制的测试数据
- 构造带序列/块缺失的时序数据做基准评测
- 用 Little 检验评估数据的 MCAR 假设

## 场景标签

 · 领域:数据挖掘/数据科学工具

## 证据(README 行号)

> L51: PyGrinder is an open-source Python toolkit for **simulating missing values and manipulating partially observed data
> L55: PyGrinder implements common statistical missingness mechanisms—including **MCAR**, **MAR**, and several **MNAR**
> L57: missingness, and block missingness. Core corruption functions support both NumPy arrays and PyTorch tensors.

## 星数曲线

```mermaid
xychart-beta
    title "WenjieDu/PyGrinder 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-13 71 → 2026-12-12 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `63ccab74fcae` · [字段定义](../../DATASET.md)*
