# joungminsung/OpenPhoneUse

⭐ 335 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 个人维护 · 中文 README

**安卓手机上的 AI 操作代理：读屏、点击、输入替你完成任务**

一个开源（MIT）Android 应用，通过 AccessibilityService 读取屏幕文本与截图，由用户选择的 AI 模型逐步决定点击、输入、滚动或打开应用，循环执行直至完成自然语言描述的任务。支持以 ChatGPT 账号登录或填入 OpenAI/Claude/Gemini/Grok 等 API key，除模型外全部在手机本地运行，无自有服务器。内置支付/删除/发送前的强制确认、密码由用户输入、Stop 按钮等安全机制；基于时间、地点、通知、设备或日历事件可固化为例行任务。需 Android 11+，从 GitHub 下载 APK 安装，不支持 iPhone 与 Play 商店上架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 AccessibilityService 驱动任意已装应用，无需 PC、root、ADB 或 Shizuku
- 支持 ChatGPT 登录或 OpenAI/Claude/Gemini/Grok/OpenRouter/Ollama 的 API key
- 支付、安全变更、删除、发送前强制确认，密码由用户手动输入
- 基于时间/地点/通知/设备/日历事件的例行任务（Routines）

## 适用场景

- 用一句话让手机自动完成多步操作，如比价、设闹钟、调字体大小
- 帮长辈或不熟悉手机的人配置设备设置
- 把重复操作固化为例行任务，如到公司自动静音
- 无电脑环境下用自然语言控制手机应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  OpenPhoneUse is a free, open-source Android app that lets an AI agent use your phone for you.
> L117: 1. **It reads the screen.** Android's AccessibilityService gives it the text and buttons, and a screenshot shows i
> L122: Everything except the AI model runs on the phone. Architecture

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 54 --> 360
    line [79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225, 239, 247, 257, 263, 271, 280, 291, 298, 303, 321, 328, 335, 335]
```

2026-12-04 79 → 2027-01-02 335（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `13491ee07eee` · [字段定义](../../DATASET.md)*
