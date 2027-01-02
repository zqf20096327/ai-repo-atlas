# jparedesDS/object-detection-models

⭐ 12 · Jupyter Notebook · MIT · 推送 2026-11-30 · [GitHub](https://github.com/jparedesDS/object-detection-models) · [官网](https://huggingface.co/jparedesDS) · 个人维护 · 中文 README

**14 个 YOLO 检测模型库：面向工业检测与电竞实时视觉**

将作者训练发布的 14 个 YOLO 微调检测器（YOLOv9/v10/11/12 架构，兼容 Ultralytics）集中在一个仓库：权重发布于 Hugging Face，附每个模型的 precision/recall/mAP 指标、复现训练笔记本与标注工具脚本（伪标签生成、类别重映射、数据集切分与增广等）。提供 git clone + pip 安装依赖、hf 下载权重、Ultralytics 推理的快速上手流程。部分 HF 仓库为 gated，需先申请访问；游戏画面使用需自行遵守平台服务条款。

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

- 14 个微调检测器覆盖 9 个领域，权重与模型卡发布于 Hugging Face
- 训练笔记本与 8 个数据集标注/增广工具脚本可复现
- 每个模型记录 precision、recall、mAP@50 与 mAP@50-95
- 支持视频、摄像头与屏幕区域的实时推理示例

## 适用场景

- 焊缝缺陷与荧光渗透检测等工业无损检测
- CS2/Valorant 等游戏中玩家、头部与武器检测
- 英雄联盟小地图英雄追踪
- 基于训练工具构建自己的 YOLO 数据集

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **A curated model zoo of YOLO-based object detectors for industrial inspection, esports and real-time computer visio
> L20: - **YOLOv9, YOLOv10, YOLO11 and YOLO12** architectures, fully compatible with Ultralytics.
> L98: model = YOLO("weights/cs2_yolov10s.pt")

## 星数曲线

```mermaid
xychart-beta
    title "jparedesDS/object-detection-models 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `aa2189e1175a` · [字段定义](../../DATASET.md)*
