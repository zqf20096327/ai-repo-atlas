# archudzik/orionAIScreenReader

⭐ 22 · Kotlin · MIT · 推送 2026-11-03 · [GitHub](https://github.com/archudzik/orionAIScreenReader) · 个人维护

**视障用户的 Android 屏幕阅读器：Gemini AI 朗读屏幕内容**

Orion 是一款运行于 Android 的屏幕阅读器应用，以无障碍服务形式工作：用户点击悬浮按钮 Read Screen 后，应用截取当前屏幕快照并发送至 Gemini AI 提取/概括信息，再通过 Android TTS 或可选的 Gemini TTS 朗读。支持简洁描述与朗读可见文本两种模式、语言/语速/语音/触感反馈配置、播放控制与诊断日志。需用户提供自己的 Gemini API key 且保持联网；APK 从 GitHub Releases 安装，源码用 Android Studio 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截屏→Gemini AI 提取信息→TTS 朗读的完整流程
- 两种阅读模式：简洁屏幕描述与朗读可见文本
- 悬浮 Read Screen 按钮与播放/暂停/重复控制
- 诊断日志可查看/分享，API key 自动脱敏

## 适用场景

- 视障或盲人用户听取 Android 屏幕上的文字与信息
- 让 AI 概括屏幕要点、跳过弹窗等无关内容
- 为需要朗读功能的无障碍场景配置语音与语速

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L4: Orion is a screen reader designed to make Android devices more accessible by using Gemini AI. It works as an accessi
> L11: - **AI-Powered**: Captures a snapshot of the current screen, sends it to Gemini AI, and reads the result aloud.
> L47: 1. **Download**: Install the Orion APK on your Android device. **Find the latest release APKs here:** https://githu

## 星数曲线

```mermaid
xychart-beta
    title "archudzik/orionAIScreenReader 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-05", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e647ff16994` · [字段定义](../../DATASET.md)*
