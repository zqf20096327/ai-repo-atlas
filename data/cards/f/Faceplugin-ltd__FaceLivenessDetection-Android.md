# Faceplugin-ltd/FaceLivenessDetection-Android

⭐ 48 · Kotlin · 推送 2026-11-27 · [GitHub](https://github.com/Faceplugin-ltd/FaceLivenessDetection-Android) · [官网](https://faceplugin.com/face-liveness-detection/) · 组织维护

**面向 Android 开发者的设备端人脸活体检测与防伪 SDK**

FacePlugin 提供的全离线 Android 活体检测 SDK 仓库，包含引擎 AAR、两个辅助库（face-liveness-kit、face-liveness-active）和演示应用。支持两种模式：被动活体对单帧打分，主动活体先过防伪门槛再执行随机顺序的动作挑战（眨眼、微笑、转头）。检测打印照片、视频重放、3D 面具与深度伪造类攻击，全部处理留在手机上，生物特征数据不出设备。引擎为闭源二进制，自用应用需联系获取绑定 applicationId 的离线许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 被动活体单帧打分 + 主动挑战序列（眨眼/微笑/转头），挑战顺序可随机化对抗重放
- 全设备端处理，无云端依赖，生物特征数据不出设备
- 引擎为 AAR 二进制分发，提供 Android/iOS/RN/Flutter/MAUI/Docker 等多平台版本
- 许可离线绑定 applicationId，可配置镜头、挑战池、阈值等参数

## 适用场景

- 在 KYC / 远程身份核验 App 中集成人脸活体检测
- 离线环境下做防打印照片与视频重放的活体验证
- 基于 face-liveness-active 库快速搭建带引导界面的活体流程

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: FacePlugin **Face Liveness Detection SDK for Android** is a fully on-device anti-spoofing engine for KYC and remote
> L35: This repository is the whole product: the **engine** (`libs/facerecognitionsdk.aar`), two **helper libraries** you 

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceLivenessDetection-Android 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-27", "2026-12-13", "2026-12-17"]
    y-axis "stars" 45 --> 49
    line [47, 46, 47, 48, 48]
```

2026-11-18 47 → 2026-12-17 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `69593b511dad` · [字段定义](../../DATASET.md)*
