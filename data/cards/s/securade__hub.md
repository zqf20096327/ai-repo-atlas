# securade/hub

⭐ 299 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/securade/hub) · [官网](https://securadeai.com) · 组织维护

**连接现有摄像头的边缘计算机视觉平台，为工业安全提供实时检测**

基于生成式 AI 的边缘计算机视觉平台，接入现有 CCTV 摄像头，用自然语言描述自动训练和微调视觉模型，免除人工数据标注。提供实时检测、PPE 合规检测、邻近预警、禁区监控、分析面板、Telegram 通知与人脸自动遮蔽等工业安全功能，本地处理不依赖云端。通过 git clone 源码配合 pip 安装，可在 Jetson GPU 设备上部署，并支持自定义图像处理插件。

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

- 零样本训练：用自然语言描述生成模型，无需人工标注
- 实时检测：PPE 合规、邻近预警、禁区监控
- 多摄像头兼容：D-link、Tapo、TP-Link、Axis、HikVision
- 插件系统：内置 YOLOv7 检测器与 OpenCV 边缘检测，支持自定义插件

## 适用场景

- 工厂车间自动检测安全帽、背心、口罩佩戴合规
- 监控工人与机械/车辆之间的安全距离并即时告警
- 在边缘设备上本地处理视频流保护工人隐私
- 为特定摄像头画面定制专属检测模型

## 场景标签

`目标检测` `人脸识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: Securade.ai HUB is a generative AI based edge platform for computer vision that connects to existing CCTV cameras an
> L4: It uses natural language text and generative AI to automatically train and fine-tune state-of-the-art computer visio
> L12: 🤖 **Zero-Shot Learning** - No manual data labeling needed - train models using natural language descriptions

## 星数曲线

```mermaid
xychart-beta
    title "securade/hub 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 296 --> 300
    line [298, 297, 298, 299, 299]
```

2026-11-27 298 → 2026-12-26 299（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `25775f8bc581` · [字段定义](../../DATASET.md)*
