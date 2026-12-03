# Faceplugin-ltd/Face-Recognition-SDK

⭐ 59 · 推送 2026-11-27 · [GitHub](https://github.com/Faceplugin-ltd/Face-Recognition-SDK) · [官网](https://faceplugin.com/face-recognition/) · 组织维护

**全离线人脸识别 SDK：1:1 核验、1:N 识别与活体检测**

FacePlugin 人脸识别 SDK 的产品入口仓库，覆盖人脸检测（边界框、关键点、姿态、质量）、1:1 核验、1:N 识别、模板提取、被动 2D 活体检测以及年龄/性别/表情/口罩等属性。全部推理在本机或自有服务器离线运行，模板存于用户自有数据库，许可证离线发放、匹配次数不限。为 Android、iOS、Flutter、React Native、.NET MAUI、Ionic、Web、Windows 与 Docker 提供各平台演示仓库，移动端默认识别阈值 0.67、活体阈值 0.5，服务器 HTTP API 端口 8092。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:1 核验、1:N 识别与被动 2D 活体检测，全部离线运行
- 同一原生引擎跨平台，模板互通，存于用户自有数据库
- 输出人脸属性：年龄、性别、表情、口罩、眼镜、眼部状态、遮挡
- 提供 Windows/Linux Docker HTTP API 及各移动端插件仓库

## 适用场景

- 在自有服务器或设备上部署身份核验与门禁访问控制
- 构建包含证件读取与活体自拍的 eKYC 流程
- 无互联网的隔离环境中运行人脸识别
- 将人脸模板存储在自己的数据库中自管理

## 场景标签

 · 领域:生物特征识别/身份核验

## 证据(README 行号)

> L7: **On-device and on-premise face recognition for Android, iOS, Flutter, React Native, .NET MAUI, Ionic, Web, Windows 
> L47: |**1:N identification**|Live search against your enrolled gallery|
> L93: No. Everything runs on your own servers or on the end user's device. Face images and templates never leave your inf

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/Face-Recognition-SDK 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-12-03"]
    y-axis "stars" 56 --> 60
    line [58, 57, 58, 59, 59]
```

2026-10-31 58 → 2026-12-03 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02abf6935005` · [字段定义](../../DATASET.md)*
