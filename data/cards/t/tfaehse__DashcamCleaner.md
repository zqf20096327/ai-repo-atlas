# tfaehse/DashcamCleaner

⭐ 160 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/tfaehse/DashcamCleaner) · 个人维护

**给行车记录仪视频自动打码人脸和车牌的工具**

面向数据保护法规下发布视频的需求，自动检测并模糊人脸与车牌，针对德国行车记录仪录像设计。基于自训练的 YOLOv8 检测网络，提供桌面图形界面、CLI 和 Docker 容器三种使用方式，支持置信度阈值、推理尺寸、模糊强度、ROI 扩大与帧记忆等参数调节，可加载不同训练参数的权重，GPU 加速下约 10 帧/秒（1080p30 输入，GTX1060）。首次运行自动下载模型并与仓库权重融合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自训练 YOLOv8 网络检测人脸与车牌并自动模糊
- 桌面 UI、CLI、Docker 容器三种使用方式
- 帧记忆选项修补单帧漏检的假阴性
- 支持动态加载不同分辨率/深度/训练参数的权重

## 适用场景

- 发布行车记录仪视频前自动打码路人面部和车牌
- 批量处理一批录像文件的脱敏
- 不懂数值图像处理也能通过图形界面完成视频打码

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  This tool allows you to automatically censor faces and number plates on dashcam footage.
> L37: Development started with an MVP using understand.ai's Anonymizer for its backend. Since then, the project has moved
> L68: On first launch, the YOLOv8 model is automatically downloaded and fused with the custom weights for face and plate 

## 星数曲线

```mermaid
xychart-beta
    title "tfaehse/DashcamCleaner 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 159 --> 161
    line [160, 160]
```

2026-12-18 160 → 2026-12-19 160（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `41bee8625a13` · [字段定义](../../DATASET.md)*
