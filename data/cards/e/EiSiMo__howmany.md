# EiSiMo/howmany

⭐ 29 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EiSiMo/howmany) · [官网](https://play.google.com/store/apps/details?id=run.moritz.howmany) · 个人维护

**Android 离线照片物体计数应用：拍照框选即数**

一款开源 Android 应用，用户拍照或从相册选图，框选其中一个目标物体后自动标记并统计图中所有相似物体，支持手动增删标记点与局部区域计数。全部计算在手机端完成，应用不申请网络权限，照片不离开设备。计数模型基于 GeCo2（以 SAM 2 为编码器），通过 ONNX Runtime 在端侧运行。GitHub/F-Droid 构建为纯开源版，Google Play 版额外包含 Google 专有应用内评价库。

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

- 拍照框选单个物体即可标记并统计全部相似物体
- 无网络权限，全部计算离线在设备端完成
- 结果可手动修正：删误检点、补漏检、限定区域
- 在 FSC-147 100 张测试图上三分之二的计数误差在 10% 以内

## 适用场景

- 清点照片里的大量同类物品（柠檬、硬币、螺丝等）
- 无网络环境下对物料或存货做拍照计数
- 对自动计数结果手动校正后使用

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5:  An Android app that counts objects in a photo, fully offline and open source.
> L66: looks like it. Everything runs on your phone. The app has no internet permission, so
> L124:  is the few-shot counting model that does the actual counting (MIT).

## 星数曲线

```mermaid
xychart-beta
    title "EiSiMo/howmany 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 27, 28, 29, 29]
```

2026-11-25 23 → 2026-12-24 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61dbebd9bd66` · [字段定义](../../DATASET.md)*
