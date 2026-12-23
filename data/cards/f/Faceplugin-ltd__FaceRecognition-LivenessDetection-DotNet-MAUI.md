# Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI

⭐ 54 · C# · 推送 2026-12-22 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**.NET MAUI 离线人脸识别与活体检测 SDK：端侧完成 1:1/1:N**

FacePlugin 提供的 .NET MAUI（C#）人脸识别与被动活体检测 SDK 仓库，包含 MAUI 应用工程、Android/iOS 原生绑定（FaceSdk）与演示 UI。功能覆盖人脸检测（边界框、关键点、姿态、属性）、模板提取与相似度、被动防伪活体检测、1:1 验证与 1:N 识别，全部在设备端运行，不连接云端服务器。原生二进制从 GitHub Releases 下载，授权为离线 license key，按应用 id 绑定，需联系厂商获取；仓库自身无 NuGet 包，通过克隆集成。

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

- 端侧 1:N 识别：注册后对摄像头帧或照片返回排序候选列表
- 被动活体（anti-spoofing）检测，支持视频帧与静态图片
- 人脸检测输出关键点、姿态、表情、年龄、性别等属性
- Android 与 iOS 使用相同引擎二进制，双端分数一致

## 适用场景

- 在银行类 App 中离线做人脸验证与防伪
- 门禁与考勤系统在设备端做 1:N 人脸识别
- 隐私优先的身份核验应用，人脸数据不出设备

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L25: FacePlugin **Face Recognition + Liveness Detection for .NET MAUI** runs face recognition and passive liveness entir
> L36: |Face detection (bounding box, landmarks, pose, attributes)|`FaceSdk.DetectAsync`|
> L37: |Passive liveness (anti-spoofing)|`FaceSdk.DetectAsync` with the liveness flag, live worker events|

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-23"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-25 53 → 2026-12-23 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a4e1b4cabf18` · [字段定义](../../DATASET.md)*
