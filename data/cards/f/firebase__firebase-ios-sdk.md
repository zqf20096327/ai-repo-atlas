# firebase/firebase-ios-sdk

⭐ 7,018 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/firebase/firebase-ios-sdk) · [官网](https://firebase.google.com) · 组织维护

**Apple 平台开发者接入 Firebase 服务的官方 SDK**

包含除 FirebaseAnalytics 外全部 Apple 平台 Firebase 库的源码，覆盖 AI Logic、认证、Firestore、云消息、Crashlytics、Remote Config、存储等产品。安装方式有 Swift Package Manager、CocoaPods（Firebase 12 为最后发布版本）、直接从 GitHub 分支/提交引用及 Carthage（实验性，仅 iOS）。macOS/Catalyst/tvOS 为官方 beta 支持，visionOS 与 watchOS 为社区支持，部分产品存在平台覆盖缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Firebase AI Logic（FirebaseAI）等 14 个开源产品库
- 支持 Swift Package Manager、CocoaPods、GitHub 源引用与 Carthage 安装
- Gemini 基础模型框架适配器以预览版形式提供
- 官方 beta 支持 macOS、Catalyst、tvOS，社区支持 visionOS/watchOS

## 适用场景

- iOS/macOS 应用接入 Firebase 认证与数据库服务
- 在 Apple 应用中调用 Gemini 基础模型
- 为应用集成崩溃上报与性能监控

## 场景标签

 · 领域:移动开发/云服务SDK

## 证据(README 行号)

> L34: Firebase is an app development platform with libraries, services, and tools to
> L42: * Firebase AI Logic (`FirebaseAI`)
> L25: > **Preview Release:** Firebase AI Logic's Gemini Foundation Models framework

## 星数曲线

```mermaid
xychart-beta
    title "firebase/firebase-ios-sdk 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6995 --> 7022
    line [6997, 6999, 7002, 7001, 7003, 7007, 7008, 7010, 7009, 7012, 7013, 7014, 7015, 7016, 7017, 7020, 7018, 7017, 7018, 7020, 7019, 7018, 7018]
```

2026-11-25 6,997 → 2026-12-24 7,018（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0109ffa20d71` · [字段定义](../../DATASET.md)*
