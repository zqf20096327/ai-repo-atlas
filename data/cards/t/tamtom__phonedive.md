# tamtom/phonedive

⭐ 76 · Swift · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/tamtom/phonedive) · [官网](https://omartamimi.com/tools/phonedive/?lang=en) · 个人维护

**Android/iOS 手机语音视觉控制助手，开源 Skydive 替代**

开源移动应用，通过实时语音与屏幕视觉让 AI 助手代为操作手机：读取屏幕（无障碍树/截屏 + Set-of-Marks 标注）、执行点击与输入、并核对结果。支持 8 种 AI 选项，包括 Gemini Live 全双工语音+视觉、OpenAI Realtime WebSocket、ChatGPT OAuth、DeepSeek 流式、OpenRouter 模型选择器及本地 Claude CLI 桥接。敏感步骤前会请求确认，API 密钥存储在本机 Keystore/Keychain。Android 提供预编译 APK，iOS 走 TestFlight 公测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 全双工语音+视觉（BidiGenerateContent WebSocket）与 OpenAI Realtime 协议接入
- 本机即时命令（stop/wait/continue 等）无需 AI 调用，Silero VAD 与 "Hey Jarvis" 唤醒词本机运行
- Android 用 AccessibilityService 执行触控，iOS 用回环 VPN + Rust idevice HID
- API 密钥仅存于 Android Keystore（AES-GCM）与 iOS Keychain

## 适用场景

- 动口不动手地开关系统设置、启动应用、在手机内执行操作
- 观看视频时继续用语音控制手机（Android 13+ 回声消除）
- 用自有 API key 选择偏好的模型来驱动手机自动化

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L1: PhoneDive: free, open-source Skydive for Android and iOS
> L20:  Your choice of AI. Skydive, Gemini, ChatGPT, OpenAI Realtime, DeepSeek, OpenRouter or Claude.
> L37: ## Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "tamtom/phonedive 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 79
    line [42, 61, 76]
```

2026-12-30 42 → 2027-01-01 76（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b933228a485d` · [字段定义](../../DATASET.md)*
