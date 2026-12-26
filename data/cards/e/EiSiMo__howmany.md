# EiSiMo/howmany

⭐ 30 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/EiSiMo/howmany) · [官网](https://play.google.com/store/apps/details?id=run.moritz.howmany) · 个人维护

**Android 离线拍照数物应用：圈选一个目标即得全图计数**

Android 应用，用于统计照片中同类物体数量：用户拍照或选图后框选其中一个目标，模型查找并标记所有相似物体，输出计数；支持拖动边界只统计局部、点击移除误检或补加漏检。完全在设备上运行（ONNX Runtime），应用无互联网权限，照片不离开手机。基于 few-shot 计数模型 GeCo2（其图像编码器来自 SAM 2）。发布渠道含 GitHub、F-Droid 与 Google Play，后者额外打包 Google 专有应用内评价库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 框选一个目标后全图标记并计数同类物体
- 无互联网权限，计数全部在手机本地运行
- 结果可人工校正：局部框选、移除误检、补加漏检
- FSC-147 基准上三分之二的计数误差在 10% 以内

## 适用场景

- 拍照数柠檬、硬币、窗户等大批量同类物体
- 不希望照片上传到网络时离线计数
- 计数后手动微调局部范围或修正个别标记

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5:  An Android app that counts objects in a photo, fully offline and open source.
> L66: looks like it. Everything runs on your phone. The app has no internet permission, so
> L124:  is the few-shot counting model that does the actual counting (MIT).

## 星数曲线

```mermaid
xychart-beta
    title "EiSiMo/howmany 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 31
    line [24, 25, 27, 28, 29, 30, 30]
```

2026-11-27 24 → 2026-12-26 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3fb988d14c1a` · [字段定义](../../DATASET.md)*
