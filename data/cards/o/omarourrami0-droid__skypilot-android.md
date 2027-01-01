# omarourrami0-droid/skypilot-android

⭐ 5 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/omarourrami0-droid/skypilot-android) · [官网](https://omarourrami0-droid.github.io/skypilot-android/) · 个人维护

**语音操控安卓手机的无障碍 AI Agent，免 PC 免 root**

开源 Android 应用：用户语音下达指令，应用读取屏幕内容并通过无障碍权限在真实应用中点击、输入、滚动，直到结果出现在屏幕上。支持 Gemini Live、OpenAI Realtime 等实时语音模型，也可接 Ollama/LM Studio/vLLM 本地后端。内置 MCP 服务器供 Claude Code/Cursor 操控手机；任务有 60 步与 12 分钟上限，发送、支付等操作需人工确认，银行与密码类应用被隐藏。APK 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音指令驱动无障碍服务在真实应用中完成任务
- 内置 MCP 服务器（19 个工具）供 Claude Code/Cursor 使用
- Skills 机制：Markdown 文件描述应用用法，无需 Kotlin
- 任务执行录制回放，银行/密码类应用被隐藏

## 适用场景

- 语音控制手机完成发消息、查通知、播放音乐等日常操作
- 设置定时或基于通知触发的自动化任务
- 从 Claude Code 或 Cursor 操控真机做应用测试
- 为自己常用的应用编写 Skill 分享给社区

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Talk to your Android phone and it does the tapping.** SkyPilot hears you, looks at your screen, and works inside 
> L33: |**Works in real apps**|It taps, types, scrolls and searches in the apps on your phone, and it sees the same screen
> L76: SkyPilot has an MCP server on the phone. It is off until you switch it on under **Settings → Use from a computer**.

## 星数曲线

```mermaid
xychart-beta
    title "omarourrami0-droid/skypilot-android 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fd3554909544` · [字段定义](../../DATASET.md)*
