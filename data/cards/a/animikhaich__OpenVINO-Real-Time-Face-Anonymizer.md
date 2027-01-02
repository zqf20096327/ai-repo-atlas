# animikhaich/OpenVINO-Real-Time-Face-Anonymizer

⭐ 11 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/animikhaich/OpenVINO-Real-Time-Face-Anonymizer) · [官网](http://animikhaich.github.io/) · 个人维护

**CPU 实时人脸模糊匿名化工具，满足视频 GDPR 合规**

基于 Intel OpenVINO 的实时人脸匿名化程序：使用 MobileNetV2 架构的 face-detection-0104 模型检测视频中人脸并模糊，在单 CPU 上实现实时处理（在 i5-10400 上实测达 59 FPS），面向将视频上传网络或供算法分析前的隐私处理需求。权重自动下载，参数集中于 config.json 配置，代码模块化。需 OpenVINO 2022.1+、Python 3；GUI 当前功能部分损坏（因网站变更），依赖社区贡献修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 轻量 OpenVINO 模型在单 CPU 上实时处理（i5-10400 实测 59 FPS）
- 模型权重缺失时自动下载
- config.json 单点参数控制
- 模块化代码，各类/函数可独立复用

## 适用场景

- 视频上传前模糊人脸以符合 GDPR 要求
- 在无 GPU 的低配硬件上做人脸匿名化
- 算法分析视频前移除个人身份信息

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L10:  Real Time Face Anonymizer
> L30: This program aims to provide an option to Anonymize or Blur faces that are visible in a video with the help of a li
> L34: Face Detection Model used: MobileNetV2 based OpenVINO face-detection-0104 Model

## 星数曲线

```mermaid
xychart-beta
    title "animikhaich/OpenVINO-Real-Time-Face-Anonymizer 星数(近 2 点)"
    x-axis ["2026-10-18", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-10-18 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69a1fed042a6` · [字段定义](../../DATASET.md)*
