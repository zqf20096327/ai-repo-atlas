# ultralytics/iSky

⭐ 88 · Swift · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/iSky) · [官网](https://apps.apple.com/us/app/isky/id1445737240) · 组织维护

**iOS 实时风格迁移相机应用，将摄像头画面转为名画风格**

Ultralytics 出品的 iOS 应用，读取 iPhone/iPad 实时摄像头画面，用五个 Core ML 风格迁移模型（candy/mosaic/rain_princess/starrynight/udnie）生成名画风格视频，点击屏幕切换风格并支持暂停/分享。仓库不含模型文件，需自行准备五个 .mlmodel 放入 Models/ 目录，再以 Xcode 构建、开发者账号签名后安装到 iOS 12.0+ 设备；App Store 亦可直接获取。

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

- 五个 Core ML 风格迁移模型实时处理摄像头视频
- 点击屏幕循环切换 5 种名画风格
- 提供 App Store 安装与 Xcode 源码构建两种获取方式

## 适用场景

- 用 iPhone/iPad 实时把眼前的画面变成名画风格
- 录制或分享风格化的视频内容
- 在 iOS 设备上测试 Core ML 实时推理效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: Welcome to the Ultralytics iSky iOS App GitHub repository! 📖 This app leverages advanced neural network style-trans
> L42: - **Core ML Style Models:** The five style-transfer models the Xcode project expects (`candy.mlmodel`, `mosaic.mlmo
> L70: - **Tap the screen to cycle through 5 different painting styles:**

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/iSky 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-23"]
    y-axis "stars" 80 --> 89
    line [81, 82, 85, 86, 88, 88]
```

2026-11-24 81 → 2026-12-23 88（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bf901ae24fa6` · [字段定义](../../DATASET.md)*
