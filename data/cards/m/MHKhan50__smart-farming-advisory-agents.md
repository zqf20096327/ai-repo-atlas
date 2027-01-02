# MHKhan50/smart-farming-advisory-agents

⭐ 9 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/smart-farming-advisory-agents) · 个人维护

**巴基斯坦农田场景下的选择性植物病害识别与转诊研究项目**

基于 PlantDoc 田间照片数据集（2,576 张、13 种作物、28 类）的植物病害咨询系统研究：CPU 基线用 HSV 直方图与 HOG 特征加逻辑回归，GPU 模型在 Kaggle 上微调 EfficientNet-B0（三种子平均）。核心机制是选择性建议——按置信度阈值决定作答或转诊农学家，并追踪“病叶判为健康”这一代价型错误。项目还复核官方测试集划分，剔除 16 张与训练集重复（部分标签冲突）的照片，得到 220 张干净测试集。以脚本与 Jupyter notebook 形式提供，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选择性建议层：按置信度阈值作答，其余转诊农学家
- 修正官方测试集划分中的 16 张重复/标签冲突照片
- CPU 基线（HOG+逻辑回归）与 GPU 模型（EfficientNet-B0）双路径
- 报告三级建议精度与代价型错误（病叶判健康）率

## 适用场景

- 复现田间照片病害识别的选择性分类实验
- 研究置信度阈值与转诊策略的权衡
- 评估数据集划分泄漏对模型评测的影响

## 场景标签

`模型评测` `微调` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L6: **A farmer sends a photo of a leaf from the field. Should the system name the disease, or say "not sure, ask an
> L13: **selective advice**: the system answers only when it is confident and refers the rest. It reports advice at three
> L28: - **CPU baseline:** an HSV colour histogram and HOG features on a 128×128 image, then logistic regression with C

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/smart-farming-advisory-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55991f7bc3e6` · [字段定义](../../DATASET.md)*
