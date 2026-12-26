# google/cameratrapai

⭐ 602 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/google/cameratrapai) · 组织维护

**为保护区研究者分类红外相机图像中的野生动物物种**

Google 训练的相机陷阱野生动物分类模型集合：由 MegaDetector 目标检测器（识别动物/人/车辆）与 SpeciesNet 物种分类器（EfficientNet V2 M 架构，2000+ 标签，6500 万图像训练）级联组成，也是 Wildlife Insights 平台的物种识别方案。以 Python 包提供，pip 安装后通过 run_model 脚本对图片文件夹批量推理，自动下载模型权重，支持按国家/州码做地理过滤与分类学归并，输出 JSON；可拆分为检测/分类/集成三步分别运行，视频处理可搭配 megadetector 包。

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

- 检测器+分类器两级级联，2000+ 物种标签，6500 万图像训练
- ISO 国家码地理过滤与分类学归并（geofencing/rollup）
- 断点续跑：中断后重跑同一命令可继续
- 模型权重可在 Kaggle 直接下载以支持离线运行

## 适用场景

- 批量处理红外相机采集的野生动物图像并输出物种识别结果
- 按地理范围过滤不合理的物种预测
- 将识别结果转入 Timelapse 等图像审查工具复核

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
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 592 --> 604
    line [593, 594, 595, 596, 597, 598, 601, 602, 603, 601, 602, 602]
```

2026-11-27 593 → 2026-12-26 602（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9eb5dbb2e088` · [字段定义](../../DATASET.md)*
