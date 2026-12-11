# FaceOnLive/Face-Liveness-Detection-SDK-Android

⭐ 221 · Kotlin · 推送 2026-12-09 · [GitHub](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [官网](https://solutions.faceonlive.si) · 组织维护

**Android 端离线人脸识别与活体检测 SDK（AAR）**

面向 Android 开发者的人脸识别与活体检测 SDK，以 AAR 二进制（约 80 MB）分发，支持 Kotlin/Java 集成，全部推理在设备端离线完成，不连云端。功能覆盖人脸检测（边界框、关键点、姿态、属性）、被动活体检测、图像质量评估、模板提取与相似度、1:N 人脸库识别、带重复检查的注册及引导式相机采集。采用离线许可证机制，密钥绑定 applicationId；集成方式为克隆仓库并复制本地模块，无 Maven 坐标。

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

- 设备端离线推理，激活后无需联网
- 被动活体（anti-spoofing）检测，支持阈值自定义
- 1:N 人脸库识别，注册数据存于 SQLite 与应用私有存储
- 引导式相机采集组件（椭圆框、实时引导）

## 适用场景

- 在自有 Android 应用中集成人脸注册与 1:N 识别
- 相机采集流程中做人脸防伪活体校验
- 离线场景下的人脸属性与质量分析

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L16:  On-device face recognition, 1:N identification and passive liveness detection SDK for Android (AAR, Kotlin/Java). 
> L35: |**1:N identification** against the on-device gallery|`FaceGallery.identify`|
> L37: |Passive liveness (anti-spoofing)|`face.liveness` · `FaceLimits.isLive`|

## 星数曲线

```mermaid
xychart-beta
    title "FaceOnLive/Face-Liveness-Detection-SDK-Android 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 220 --> 222
    line [221, 221]
```

2026-12-10 221 → 2026-12-11 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `db6a7d274bf4` · [字段定义](../../DATASET.md)*
