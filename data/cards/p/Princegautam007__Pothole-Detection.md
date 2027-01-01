# Princegautam007/Pothole-Detection

⭐ 14 · Jupyter Notebook · 推送 2026-12-03 · [GitHub](https://github.com/Princegautam007/Pothole-Detection) · 个人维护

**用 YOLOv8 检测路面坑洞图像/视频并分级严重度**

基于 YOLOv8n 的坑洞检测项目：对道路图像与视频帧执行目标检测，并按检测框相对面积将坑洞分为低/中/高三级严重度（作者注明是初步面积启发式，非工程评估）。以 Jupyter/Colab 笔记本形式提供完整流程：Roboflow 下载数据、加载预训练模型训练 50 个 epoch、用 Precision/Recall/mAP/F1 评估、生成标注图像与预测结果。数据集与训练权重未包含在仓库中，需另行准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLOv8n 检测图像与视频中的坑洞
- 按检测框相对面积分低/中/高三级严重度
- 提供训练、评估、推理完整笔记本流程
- 输出标注图像、预测结果与评估图表

## 适用场景

- 对道路巡拍图像做坑洞检测标注
- 学习 YOLOv8 目标检测的完整训练评估流程
- 探索视频帧序列中的坑洞识别

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: This project presents an AI-powered **Pothole Detection System** using YOLOv8 (You Only Look Once) and Computer Visi
> L8: The system detects potholes in road images and videos and classifies their severity into three categories: **Low, Me

## 星数曲线

```mermaid
xychart-beta
    title "Princegautam007/Pothole-Detection 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-12-16 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a405c6591077` · [字段定义](../../DATASET.md)*
