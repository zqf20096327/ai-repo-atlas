# Jordan-Pierce/CoralNet-Toolbox

⭐ 60 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/Jordan-Pierce/CoralNet-Toolbox) · [官网](https://pypi.org/project/coralnet-toolbox/) · 组织维护

**底栖图像人工校对标注与模型训练的桌面工具箱**

面向海洋生态研究的 CoralNet 配套桌面工具（PyQt），将点/矩形/多边形标注、图像分类、目标检测、实例分割与 SAM 辅助分割整合在同一工作流中，支持在标注基础上训练自己的分类模型，界面显示 CPU/单 GPU/多 GPU/Apple Metal 设备状态。通过 conda+uv/pip 安装，macOS 因 PyQtADS 依赖需用 Docker。定位为非官方工具箱，扩展 CoralNet 平台的标注与建模流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Patch/Rectangle/Multi-Polygon 三类标注工具
- 支持图像分类、目标检测、实例分割模型训练
- 集成 Segment Anything (SAM) 辅助分割
- GPU 状态指示器覆盖 CPU/单 GPU/多 GPU/Apple Silicon

## 适用场景

- 为珊瑚礁底栖照片做逐点与多边形物种标注
- 在人工校对的标注数据上训练自己的分类模型
- 在 CoralNet 工作流中统一管理标注、数据处理与建模

## 场景标签

`目标检测` `模型训练` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4:  AI-Powered Annotation for Coral Reef Analysis . An unofficial toolkit to supercharge your CoralNet workflows.
> L124: ### 🤖 **AI-Powered Analysis**
> L126: |Classification **🧠 Image Classification**|Object Detection **🎯 Object Detection**|Instance Segmentation **🎭 Insta

## 星数曲线

```mermaid
xychart-beta
    title "Jordan-Pierce/CoralNet-Toolbox 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-29", "2026-12-03", "2026-12-08"]
    y-axis "stars" 56 --> 61
    line [57, 58, 59, 60, 60]
```

2026-11-08 57 → 2026-12-08 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `711f0761b327` · [字段定义](../../DATASET.md)*
