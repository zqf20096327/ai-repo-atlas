# Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI

⭐ 54 · C# · 推送 2026-11-27 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**给 .NET MAUI 开发者的设备端人脸识别与活体检测 SDK**

FacePlugin 的 .NET MAUI（C#）SDK 与演示应用：在设备本地运行人脸识别、1:1 验证、1:N 识别与被动活体检测，数据不上传服务器。功能覆盖人脸检测（边界框、关键点、姿态、表情、年龄性别属性）、模板提取与相似度比对、注册裁剪、许可证激活与状态查询。仓库含 MAUI 应用工程、Android/iOS 原生绑定（FaceSdk）与五标签演示 UI；原生二进制需从 Release 页下载，无 NuGet 包，自建应用需联系获取绑定应用 id 的离线许可证。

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

- 1:N 识别：注册后对相机帧返回排序候选列表，模板保留在设备端
- 被动活体（反欺骗）检测，支持相机帧与照片
- 人脸检测输出关键点、姿态、表情、年龄、性别与质量
- 许可证离线激活，绑定 application id / bundle id

## 适用场景

- 在银行类 App 中做设备端人脸验证与身份核验
- 门禁/考勤场景下离线 1:N 人脸识别
- 隐私优先应用中不上传人脸数据完成活体检测

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L25: FacePlugin **Face Recognition + Liveness Detection for .NET MAUI** runs face recognition and passive liveness entir
> L35: |**1:N identification** on a live camera feed|`StartVideoWorkerAsync` · `SyncDatabaseAsync` · `AddFrameAsync` · `Po
> L37: |Passive liveness (anti-spoofing)|`FaceSdk.DetectAsync` with the liveness flag, live worker events|

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-DotNet-MAUI 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-11"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-25 53 → 2026-12-11 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `82c23f88aa47` · [字段定义](../../DATASET.md)*
