# google/cameratrapai

⭐ 603 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/google/cameratrapai) · 组织维护

**保护研究者用 AI 识别红外相机图像中的野生动物物种**

Google 发布的物种识别模型级联：MegaDetector 检测相机陷阱图像中的动物/人/车辆，SpeciesNet 分类器（EfficientNet V2 M，2000+ 标签，6500 万图像训练）将检测目标分类到物种级，集成地理过滤与分类学归并，输出 JSON 格式预测。经 pip 安装 Python 包运行，可分步执行检测/分类/集成；支持视频（配合 megadetector 包）与 NVIDIA GPU 加速；模型权重可从 Kaggle 直接下载以供离线使用。也用于 Wildlife Insights 平台。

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

- 两模型级联：MegaDetector 目标检测 + SpeciesNet 物种分类（2000+ 标签）
- 支持按 ISO 国家代码地理过滤预测并做分类学归并
- run_model 可断点续跑，权重可从 Kaggle 下载供离线使用
- 输出可转换为 MegaDetector 格式以导入 Timelapse 等审查工具

## 适用场景

- 批量处理野生动物相机陷阱图像并识别物种
- 将识别结果导入 Timelapse 等图像审查工具复核
- 在 GPU 服务器或 CPU 环境离线批量分类野外监测图像

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: This repository hosts code for running a cascade of two AI models: (1) an object detector that finds objects of int
> L15: The species classifier (SpeciesNet) was trained at Google using a large dataset of camera trap images and an Effici

## 星数曲线

```mermaid
xychart-beta
    title "google/cameratrapai 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 589 --> 604
    line [590, 591, 593, 594, 595, 596, 597, 598, 601, 602, 603, 603]
```

2026-11-20 590 → 2026-12-19 603（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `94798cb68acb` · [字段定义](../../DATASET.md)*
