# google/cameratrapai

⭐ 606 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/google/cameratrapai) · 组织维护

**谷歌开源的红外相机图像野生动物物种识别模型级联**

SpeciesNet 由检测与分类两级模型级联组成：先用 MegaDetector 检测相机陷阱图像中的动物/人/车辆，再用基于 EfficientNet V2 M、在 65M+ 图像上训练的分类器输出 2000+ 标签（物种、高级阶元、空白/车辆），含地理围栏过滤与分类学归并机制。提供 Python 包与命令行脚本，模型权重可从 Kaggle 直接下载，支持离线断点续跑，是 Wildlife Insights 平台的识别后端。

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

- 检测器+分类器两阶段级联，输出 2000+ 标签
- 支持按国家/州代码做地理围栏预测过滤
- run_model 自动下载权重并支持中断后续跑
- 输出 JSON，可转换为 MegaDetector/Timelapse 兼容格式

## 适用场景

- 批量识别红外触发相机采集的野生动物图像
- 在 Wildlife Insights / Animl 等平台外本地处理相机陷阱数据
- 按地理区域过滤物种预测以减少误判

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: This repository hosts code for running a cascade of two AI models: (1) an object detector that finds objects of int
> L15: The species classifier (SpeciesNet) was trained at Google using a large dataset of camera trap images and an Effici

## 星数曲线

```mermaid
xychart-beta
    title "google/cameratrapai 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 594 --> 607
    line [595, 596, 597, 598, 601, 602, 603, 601, 602, 603, 606, 606]
```

2026-12-03 595 → 2027-01-02 606（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c0558b8a59bc` · [字段定义](../../DATASET.md)*
