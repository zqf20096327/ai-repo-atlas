# EndLess728/react-native-mediapipe-posedetection

⭐ 31 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EndLess728/react-native-mediapipe-posedetection) · [官网](https://endless728.github.io/react-native-mediapipe-posedetection/) · 个人维护

**React Native/Expo 实时人体姿态检测库（MediaPipe，33 关键点）**

基于 Google MediaPipe 的 React Native 姿态检测库，通过 VisionCamera 帧处理器实现摄像头实时检测，输出每人 33 个身体关键点及归一化到屏幕坐标的转换；支持静态图片检测、视频文件模式、GPU/CPU 委托、FPS 节流与分割掩码输出。仅支持 React Native 新架构（TurboModules），需 RN 0.74+、Android API 24+，并提供 Expo config plugin 自动拷贝模型文件。附带可下载 APK/IPA 的演示应用。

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

- 实时摄像头与静态图片姿态检测，每人 33 个关键点
- VisionCamera 帧处理器与 GPU/CPU 委托可选
- Expo config plugin 在 prebuild 时自动拷贝模型文件
- iOS 端内置事件节流与可配置 FPS 限制

## 适用场景

- 在健身类 App 中实时跟踪动作并计数（深蹲/俯卧撑等）
- 对照片中的多人姿态做离线检测
- 在 Expo 项目中集成 MediaPipe 姿态模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: High-performance pose detection for React Native using Google's MediaPipe models with optimized frame processing for
> L22: - 🎯 33 pose landmarks per detected person
> L17: > This library **only supports** React Native's **New Architecture** (Turbo Modules). You must enable the New Archi

## 星数曲线

```mermaid
xychart-beta
    title "EndLess728/react-native-mediapipe-posedetection 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-26", "2026-11-27", "2026-12-09"]
    y-axis "stars" 28 --> 32
    line [30, 29, 31, 31]
```

2026-11-10 30 → 2026-12-09 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `397c2b57c15b` · [字段定义](../../DATASET.md)*
