# RizwanMunawar/yolov7-object-tracking

⭐ 654 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/RizwanMunawar/yolov7-object-tracking) · [官网](https://rizwanai.com) · 个人维护

**基于 YOLOv7 与 SORT 的目标检测与多目标跟踪脚本工具**

提供检测与跟踪两类运行脚本：detect.py 做目标检测，detect_and_track.py 结合 SORT 算法实现带 ID 的多目标跟踪。支持视频文件、网络摄像头、外接摄像头与 IP 摄像头流作为输入，可按类别过滤、输出彩色轨迹、保存轨迹质心/ID/边界框坐标到 txt。预训练权重自动下载，结果保存至 runs/detect/obj-tracking。安装方式为 git clone 源码后用 pip 安装 requirements.txt，无 Docker 或打包发行渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLOv7 检测与 SORT 跟踪结合，输出带 ID 的轨迹
- 支持 webcam、外接摄像头、IP 摄像头流等多种输入源
- 已支持 Ultralytics YOLOv8 权重（yolov8n.pt）
- 可保存轨迹质心、对象 ID、边界框维度到 txt 文件

## 适用场景

- 对视频中的行人等特定类别做检测并分配跟踪 ID
- 接入摄像头或 IP 摄像头流做实时检测跟踪
- 导出逐帧轨迹坐标供后续分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: ## YOLOv7 Object Tracking 🚀
> L69:  - **Object tracking**:
> L71:       python detect_and_track.py --weights yolov7.pt

## 星数曲线

```mermaid
xychart-beta
    title "RizwanMunawar/yolov7-object-tracking 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-17", "2026-12-23"]
    y-axis "stars" 652 --> 655
    line [653, 654, 654]
```

2026-11-24 653 → 2026-12-23 654（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8f6bbbe506ed` · [字段定义](../../DATASET.md)*
