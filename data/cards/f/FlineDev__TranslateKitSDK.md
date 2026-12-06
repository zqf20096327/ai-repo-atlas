# FlineDev/TranslateKitSDK

⭐ 216 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/FlineDev/TranslateKitSDK) · [官网](https://translatekit.app) · 个人维护

**给 Swift 开发者的预翻译字符串库：40 种语言 2000+ 条常用文案**

面向 Apple 平台的 Swift 本地化库：提供 2,000+ 条预翻译字符串，覆盖约 40 种 iOS 系统语言，可用语言尽量取自 Apple 官方翻译以保持与系统 UI 一致。字符串按 250+ 条核心集合与 26 个 App Store 类别扩展模块两层组织，每模块仅增加约 1MB 体积；配合 Xcode 自动补全按 `TK.` 前缀浏览与模糊匹配。通过 Swift Package Manager 安装，2.0 版移除了 1.x 的宏，迁移指南附有供 AI 助手转换调用点的提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,000+ 预翻译字符串，覆盖约 40 种 Apple 平台语言，部分采用 Apple 官方翻译
- 26 个 App Store 类别扩展模块，按类别单一 import 即含核心字符串
- Xcode 自动补全浏览分类并模糊匹配，附英文预览与用法提示
- 包无依赖、无宏，约 1MB 体积增量

## 适用场景

- Swift 应用中直接调用常用按钮/提示文案，省去逐条翻译
- 按应用所属 App Store 类别引入对应的文案扩展模块
- 从 1.x 宏版本迁移到 2.0 时借助 AI 助手转换调用

## 场景标签

 · 领域:开发工具/本地化

## 证据(README 行号)

> L65: The package has no dependencies and no macros, so Xcode and CI never ask you to trust anything.
> L69: Version 2.0 removed the `#tk` / `#tkm` macros and the `Lite` variants (`TranslateKitLite` is now simply `TranslateK
> L89:  AI-powered app localization with unmatched accuracy. Fast & easy: AI & proofreading, 125+ languages, market insigh

## 星数曲线

```mermaid
xychart-beta
    title "FlineDev/TranslateKitSDK 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 215 --> 217
    line [216, 216]
```

2026-11-06 216 → 2026-12-06 216（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `60f52031dba1` · [字段定义](../../DATASET.md)*
