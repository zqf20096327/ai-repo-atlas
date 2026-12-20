# joreilly/OnDeviceAI

⭐ 51 · Kotlin · 推送 2026-12-18 · [GitHub](https://github.com/joreilly/OnDeviceAI) · 个人维护

**iOS/Android 端上 AI 的 Compose Multiplatform 示例**

极简的 Compose Multiplatform 示例工程，演示在 iOS 与 Android 上调用端上 AI 生成能力：iOS 使用 Foundation Model Framework，Android 使用 MLKit GenAI Prompt API。通过 Kotlin 的 PromptApi 接口统一两端实现，Swift 实现传入共享 KMP 代码，由 Compose UI 调用。工程拆分为 composeApp 共享库、androidApp 与 iosApp 三个模块，作者说明该拆分为满足 AGP 9 的模块约束，当前用顶层变量注入实现，属简化处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iOS 端使用 Foundation Model Framework，Android 端使用 MLKit Prompt API
- 单一 PromptApi 接口统一两端实现，Swift 实现传入共享 KMP 代码
- Compose Multiplatform UI 跨平台调用端上模型

## 适用场景

- 学习如何在 KMP 工程中接入 iOS/Android 端上 AI API
- 参考跨平台 Prompt API 的抽象与双端实现方式

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Extremely minimal Compose Multiplatform sample that demonstrates use of on-device AI
> L4: on iOS and Android. Specifically it uses Foundation Model Framework on iOS and [MLKit
> L5: Prompt API](https://developers.google.com/ml-kit/genai/prompt/android/get-started) on Android.

## 星数曲线

```mermaid
xychart-beta
    title "joreilly/OnDeviceAI 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-06", "2026-12-20"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-11-21 49 → 2026-12-20 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a430beaecd45` · [字段定义](../../DATASET.md)*
