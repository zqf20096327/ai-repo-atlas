# Faceplugin-ltd/FaceRecognition-LivenessDetection-Flutter

⭐ 26 · Dart · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-Flutter) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**为 Flutter 开发者提供设备端人脸识别与活体检测 SDK**

FacePlugin 的 Flutter 插件（face_recognition_sdk），将人脸识别与被动活体检测完全运行在设备端，不向服务器发送数据。功能覆盖 1:1 人脸验证、1:N 人脸识别（返回排序候选列表）、人脸检测（边界框、关键点、姿态、属性）、图像质量评估与模板提取。仓库含插件本体、Android/iOS 原生桥接与示例应用。引擎二进制需从 Release 页单独下载，使用需联系厂商获取绑定应用 id 的离线许可证密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:N 人脸识别：注册后对摄像头帧或照片返回排序候选列表
- 被动活体检测（防伪）与图像质量、关键点、年龄性别属性输出
- 完全设备端运行，无需云服务
- 提供跨平台产品线：Android/iOS/React Native/MAUI/Cordova/Capacitor

## 适用场景

- 在银行或身份核验类 App 中做 eKYC 人脸验证与活体检测
- 门禁/考勤应用中离线注册人员并做 1:N 识别
- 对照片批量提取人脸属性与关键点

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L25: FacePlugin **Face Recognition + Liveness Detection for Flutter** runs face recognition and passive liveness entirel
> L27: This repository is the whole product: the **Flutter plugin** (`face_recognition_sdk`), the native bridges for Andro

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-Flutter 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f0bc2bce8c07` · [字段定义](../../DATASET.md)*
