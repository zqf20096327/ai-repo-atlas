# google/cameratrapai

⭐ 602 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google/cameratrapai) · 组织维护

**野生动物相机陷阱图像的物种识别模型级联（Google）**

Google 发布的相机陷阱（红外触发相机）图像野生动物分类模型组合：先由 MegaDetector 检测动物、人类与车辆，再由基于 EfficientNet V2 M 训练的 SpeciesNet 分类器将目标归入 2000+ 标签（物种、更高阶元与 blank/vehicle 等非动物类），训练数据超过 6500 万张、覆盖多种地理区域。以 Python 包发布，支持 run_model 一键运行或分步运行检测器/分类器/集成三阶段，支持按 ISO 国家码做地理过滤与分类学 rollup，输出 JSON 格式并可转换为 MegaDetector 格式导入 Timelapse 等审阅工具。该级联也被 Wildlife Insights 平台采用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测器+分类器两级级联，2000+ 物种及非动物标签
- 6500 万张地理多样化图像训练，支持国家/州级地理过滤
- 自动下载模型权重，支持断点续跑与分步运行
- JSON 输出可转 MegaDetector 格式，兼容 Timelapse 等工具

## 适用场景

- 批量自动分类红外相机拍摄的野生动物图像
- 为保护区野生动物监测节省人工审图时间
- 按所在国家/地区过滤不合理的物种预测
- 离线环境下通过 Kaggle 直接下载权重使用

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: An ensemble of AI models for classifying wildlife in camera trap images.
> L11: This repository hosts code for running a cascade of two AI models: (1) an object detector that finds objects of int
> L15: The species classifier (SpeciesNet) was trained at Google using a large dataset of camera trap images and an Effici

## 星数曲线

```mermaid
xychart-beta
    title "google/cameratrapai 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27"]
    y-axis "stars" 592 --> 604
    line [593, 594, 595, 596, 597, 598, 601, 602, 603, 601, 602, 602]
```

2026-11-28 593 → 2026-12-27 602（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ff1772170968` · [字段定义](../../DATASET.md)*
