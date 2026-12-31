# ultralytics/iSky

⭐ 88 · Swift · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ultralytics/iSky) · [官网](https://apps.apple.com/us/app/isky/id1445737240) · 组织维护

**iOS 实时神经风格迁移相机应用：把摄像头画面变成名画风**

Ultralytics 出品的 iOS 应用，通过 Core ML 风格迁移模型对 iPhone/iPad 实时摄像头视频做风格化处理，支持 5 种绘画风格（星夜、Candy、Mosaic、Rain Princess、Udnie），点按屏幕切换风格，可暂停/播放视频并分享生成画面。App Store 有分发；源码需用 Xcode 自行构建，且 5 个 .mlmodel 模型文件不随仓库提供，需自行放置到 Models/ 目录后才能编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时神经风格迁移摄像头应用，5 种绘画风格点按切换
- 基于 Core ML 模型（candy/mosaic/rain_princess/starrynight/udnie）
- 支持暂停/播放实时视频与画面分享
- App Store 分发，同时提供源码用 Xcode 构建

## 适用场景

- 用 iPhone/iPad 实时把摄像头画面渲染成名画风格
- 把风格化画面录制或分享给他人
- 作为 Core ML 模型在 iOS 上实时推理的参考工程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Welcome to the Ultralytics iSky iOS App GitHub repository! 📖 This app leverages advanced neural network style-trans
> L42: - **Core ML Style Models:** The five style-transfer models the Xcode project expects (`candy.mlmodel`, `mosaic.mlmo
> L70: - **Tap the screen to cycle through 5 different painting styles:**

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/iSky 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-31"]
    y-axis "stars" 81 --> 89
    line [82, 85, 86, 88, 88]
```

2026-12-01 82 → 2026-12-31 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cbb26caefcbf` · [字段定义](../../DATASET.md)*
