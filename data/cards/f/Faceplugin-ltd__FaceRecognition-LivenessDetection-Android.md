# Faceplugin-ltd/FaceRecognition-LivenessDetection-Android

⭐ 476 · Kotlin · 推送 2026-12-22 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-Android) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**Android 端侧人脸识别与活体检测 SDK，面向 eKYC/身份验证**

FacePlugin 的 Android SDK，提供完全端侧运行的人脸识别与被动活体检测：1:N 识别（设备本地人脸库检索）、1:1 相似度比对、人脸检测（边界框/关键点/姿态/属性）、图像质量评分与注册去重。仓库含引擎 AAR、两个辅助库模块和演示应用，五个模型内嵌于引擎资产。许可密钥离线激活并绑定 applicationId，需联系厂商获取；演示应用自带示例密钥。要求 Android minSdk 24、实体手机（模拟器摄像头不可用于活体检测）。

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

- 1:N 识别基于设备本地人脸库，人脸数据不出设备
- 被动活体检测（防伪/呈现攻击检测）支持摄像头帧与静态图
- 引导式摄像头采集（椭圆遮罩、实时提示）可选模块
- 五个模型（检测/关键点/属性/识别/活体）内嵌于 AAR 引擎

## 适用场景

- 银行类应用的端侧人脸核身与活体校验
- 门禁/考勤等本地人脸库 1:N 人员识别
- 隐私优先的 eKYC 身份验证流程集成

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: FacePlugin **Face Recognition + Liveness Detection for Android** runs face recognition and passive liveness entirel
> L29: |**1:N identification** against the on-device gallery|`FaceGallery.identify`|
> L63: |3|A **physical** phone. The emulator has no usable camera for liveness|

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-Android 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24"]
    y-axis "stars" 473 --> 477
    line [475, 476, 474, 475, 474, 475, 476, 476]
```

2026-11-25 475 → 2026-12-24 476（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2ea4f61674f6` · [字段定义](../../DATASET.md)*
