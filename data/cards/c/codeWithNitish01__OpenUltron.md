# codeWithNitish01/OpenUltron

⭐ 4,345 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows/Android 语音 AI 助手：对话并代为操作设备**

面向 Windows 10/11 与 Android 的开源语音助手，支持语音问答、提醒、日历/Gmail 读取、摄像头识物，以及 Pilot 模式——用 AI 光标代用户点击、滚动、输入；发帖、发送、购买、删除等风险操作前先询问确认。模型来源可选本地 Ollama/Gemma、OpenRouter/NVIDIA/Google 免费 key 或付费 key。PC 端需 uv、Node.js 源码安装；Android 提供 APK。作者标注为测试版本，无 Play Store/iOS 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Pilot 模式由 AI 读取屏幕控件并代为点击、滚动、输入，风险操作前需确认
- PC 端离线唤醒词与语音识别，Voice ID 只响应机主声音
- 三种模型方式：本机 Ollama/Gemma、OpenRouter/NVIDIA/Google 免费 key、自有付费 key
- 手机与 PC 经 QR 码/Tailscale 连接，共享聊天历史

## 适用场景

- 语音向 PC/手机提问并让其代做操作
- 让 Pilot 代为发帖、填表等屏幕操作
- 隐私敏感场景下用本地模型全离线运行
- 手机与 PC 共享同一助手会话

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Talk to your PC or your phone. It answers. Then it does the work.
> L55: |**Pilot**: clicks or taps, scrolls and types in your apps|✅|✅ Android 11+|
> L95: - **Three ways to think.** Your PC's brain, free keys from OpenRouter, NVIDIA or Google, or Google's Gemma on the p

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 4779
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462, 3810, 4345]
```

2026-12-02 4 → 2026-12-26 4,345（+4,341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `44582058ca0c` · [字段定义](../../DATASET.md)*
