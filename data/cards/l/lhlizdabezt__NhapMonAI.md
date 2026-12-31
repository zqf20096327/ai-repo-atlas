# lhlizdabezt/NhapMonAI

⭐ 40 · Jupyter Notebook · 推送 2026-12-15 · [GitHub](https://github.com/lhlizdabezt/NhapMonAI) · [官网](https://github.com/lhlizdabezt/NhapMonAI/releases/latest) · 个人维护

**读取图像/视频中越南车牌并做本地门禁核验的桌面应用**

七人课程团队（VNUHCM 大学科学院人工智能导论课）开发的项目仓库：YOLOv9s 检测车牌区域，FastALPR/fast-plate-ocr 对裁剪区域做字符识别，桌面应用用 OpenCV 读取图像与视频并展示归一化后的文本；PlateGate PC 演示通过 HTTP 接收车牌字符串并与本地白名单比对。仓库包含 Kaggle 训练/验证 notebook、9,463 张验证图上的指标记录、报告与打包应用，通过 Git LFS 管理大型文件，复现步骤针对 Windows 命令行编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLOv9s 检测 + FastALPR/fast-plate-ocr OCR 的两段式车牌识别流程
- PlateGate PC 本地白名单门禁演示（HTTP 端口 8765，GET /health、POST /scan）
- 保存的验证结果检查脚本，仅用 Python 标准库即可复核指标
- 训练与验证 notebook（Kaggle）及打包应用归档

## 适用场景

- 在图像或视频中检测并读取越南车牌
- 用本地白名单演示车辆通行判定流程
- 复核 notebook 保存的检测器验证指标记录

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Our seven-person team built a desktop application that reads Vietnamese license plates in images and video. A YOLO d
> L13: The Python app uses OpenCV for images and video. Ultralytics YOLO returns bounding boxes for potential plates. Fast

## 星数曲线

```mermaid
xychart-beta
    title "lhlizdabezt/NhapMonAI 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 23 --> 41
    line [24, 25, 26, 27, 28, 31, 33, 34, 35, 36, 37, 38, 40]
```

2026-12-01 24 → 2026-12-31 40（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65badb24aafa` · [字段定义](../../DATASET.md)*
