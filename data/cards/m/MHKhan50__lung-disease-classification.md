# MHKhan50/lung-disease-classification

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/lung-disease-classification) · 个人维护

**面向科研者复现与检验胸片多标签分类器的校准研究**

在 NIH ChestX-ray14 上做 14 类胸部病灶多标签分类的研究代码库：用 DenseNet121 与 EfficientNet-B0 训练，重点评估概率校准（Platt scaling）、类权重效应、种子间差异、性别/年龄/体位子组表现与 Grad-CAM 分析，并在 CheXpert 上做外部验证。含三个版本目录、Kaggle 训练 notebook、分析脚本、单元测试、预印本论文与一个浏览器端 Hugging Face 在线 demo。声明仅用于研究，非医疗设备、不可用于诊断。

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

- 多种子 DenseNet121 训练与验证集拟合的 Platt 校准（ECE 从约 0.27 降至 0.011）
- 在 CheXpert 64,534 名患者上不重训练的外部验证与校准迁移分析
- 性别、年龄、体位子组 AUROC 分析与 Grad-CAM 案例图
- DenseNet121 导出 ONNX 并支持浏览器端在线 demo（图像不上传服务器）

## 适用场景

- 复现论文中的胸片多标签分类与校准实验
- 研究模型概率在跨数据集/跨人群下的校准迁移问题
- 分析子组差异与标签噪声对胸片分类评估的影响

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L6: Multi-label classification of 14 thoracic findings on the **NIH ChestX-ray14** dataset, with a focus on whether the 
> L16: **Live demo on Hugging Face**: upload a frontal chest X-ray and get calibrated probabilities for 14 findings with a
> L18: **Paper (preprint)**: *Class Weights Miscalibrate Chest X-ray Classifiers by a Predictable Amount*, doi:10.5281/zen

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/lung-disease-classification 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `701b94008056` · [字段定义](../../DATASET.md)*
