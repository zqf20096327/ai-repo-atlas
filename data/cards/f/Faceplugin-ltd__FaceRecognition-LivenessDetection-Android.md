# Faceplugin-ltd/FaceRecognition-LivenessDetection-Android

⭐ 476 · Kotlin · 推送 2026-12-04 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-Android) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**Android 端离线人脸识别与活体检测 SDK，用于 eKYC**

FacePlugin 面向 Android 的人脸识别与被动活体检测 SDK：提供 1:N 人脸识别（设备内 gallery 检索）、1:1 相似度比对、人脸检测（边界框/关键点/姿态/属性）、图像质量评估与重复检查注册。全部计算在设备本地完成，不向服务器发送数据。以 AAR 引擎加两个辅助 library 模块提供，附演示应用；引擎需下载（约 80 MB），许可证离线激活并绑定 applicationId，需联系厂商获取自己的 key。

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

- 1:N 人脸识别，gallery 存于设备本地，人脸数据不离机
- 被动活体/反欺骗检测（Passive Liveness / PAD）
- 注册重复检查、阈值可配置（FaceLimits）与调用报告 CallReport
- 提供 iOS/React Native/Flutter/MAUI 等多平台版本仓库

## 适用场景

- 在银行或门禁应用中做离线人脸核身
- eKYC 身份验证流程中防止照片/屏幕攻击
- 在无网络的设备上做人脸黑白名单识别

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: FacePlugin **Face Recognition + Liveness Detection for Android** runs face recognition and passive liveness entirel
> L29: |**1:N identification** against the on-device gallery|`FaceGallery.identify`|
> L31: |Passive liveness (anti-spoofing)|`face.liveness` · `FaceLimits.isLive`|

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-Android 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 473 --> 477
    line [475, 476, 474, 475, 474, 475, 476, 476]
```

2026-11-25 475 → 2026-12-12 476（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8b5b5acbdaf3` · [字段定义](../../DATASET.md)*
