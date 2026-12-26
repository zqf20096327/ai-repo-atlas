# visionbyangelic/generalizable-fatigue-detection-fatigueset-drozy

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-11-21 · [GitHub](https://github.com/visionbyangelic/generalizable-fatigue-detection-fatigueset-drozy) · 个人维护

**检验 EEG 疲劳检测跨人泛化能力的泄漏受控研究管线**

以 FatigueSet（12 人 Muse S EEG）与 DROZY（13 人临床 PSG EEG）两个数据集，在泄漏受控的评估设计下测量疲劳检测模型在未见被试上的表现：窗口内、跨会话、留一被试三档评估，比较带功率+逻辑回归基线与 EEGNet 1D-CNN，并包含预注册决策规则、置换零分布与阳性对照。结果为估计值加置信区间。数据集不随代码分发，需从官方渠道获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三档泄漏受控评估：会话内、跨会话、留一被试（LOPO）
- EEGNet CNN 与带功率基线在相同窗口集上对比
- 预注册决策规则、阳性对照与 mask-only 对照等诊断
- 窗口质量掩码与有效性指示通道设计

## 适用场景

- 复现 EEG 疲劳检测跨被试泛化实验
- 为可穿戴生理信号研究搭建防泄漏评估管线
- 教学中演示评估泄漏如何抬高文献报告的准确率

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: - **RQ2, Model comparison.** On identical, honest splits, does an EEGNet 1D-CNN trained on raw EEG plus two validit
> L28: - **Evaluation:** within-subject, leave-one-session-out, and leave-one-participant-out (LOPO), with normalisation, 

## 星数曲线

```mermaid
xychart-beta
    title "visionbyangelic/generalizable-fatigue-detection-fatigueset-drozy 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e808f2bf4d91` · [字段定义](../../DATASET.md)*
