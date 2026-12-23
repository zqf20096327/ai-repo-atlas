# giansha/COGNOS

⭐ 10 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/giansha/COGNOS) · [官网](https://icml.cc/virtual/2026/poster/60841) · 个人维护

**时间序列异常检测的残差增强框架：改造训练目标与打分管线**

论文 COGNOS 的官方研究代码：面向基于重构的时间序列异常检测，作为模型无关的增强层接入已有骨干模型。机制包含两个组件——GWNR 损失在训练时约束重构残差接近高斯白噪声，ARKS 卡尔曼平滑在推理时基于残差统计生成更稳定的异常分数。支持 Autoformer、TimesNet、DLinear 等 9 个重构式骨干，在 MSL、SMAP、PSM、SWaT、UCR 等基准上报告 Affiliation-F1 等指标，通过训练脚本开关选项启用。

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

- GWNR 损失：训练时将重构残差塑形为高斯白噪声
- ARKS：自适应残差卡尔曼平滑生成异常分数
- 支持 9 个重构式骨干模型（Autoformer/TimesNet/DLinear/KANAD 等）
- 在 MSL/SMAP/PSM/SWAN/SWaT/GECCO/UCR 多个基准上评测

## 适用场景

- 为已有重构式异常检测模型替换训练目标与打分管线
- 复现论文中多基准多骨干的异常检测实验
- 在工业/航天时序数据上对比增强前后的 F1 指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: COGNOS is a model-agnostic enhancement framework for reconstruction-based time series anomaly detection. It is desig
> L34: 1. **GWNR Loss**: encourages residuals to behave like Gaussian white noise during training.
> L35: 2. **ARKS**: uses the learned residual statistics to produce more stable anomaly scores at inference.

## 星数曲线

```mermaid
xychart-beta
    title "giansha/COGNOS 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2b39f73eb96a` · [字段定义](../../DATASET.md)*
