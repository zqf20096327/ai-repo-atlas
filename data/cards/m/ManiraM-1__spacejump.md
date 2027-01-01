# ManiraM-1/spacejump

⭐ 43 · Kotlin · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/ManiraM-1/spacejump) · [官网](https://github.com/ManiraM-1/spacejump/releases/latest) · 个人维护

**语音操控 Android 手机的开源 GUI 代理应用**

SpaceJump 是一个 Android 应用：用户说一句话，它读取屏幕并代替用户点击、输入、滚动，跨应用完成任务，无需电脑与数据线。AI 模型通过 OpenRouter 调用（默认主模型 deepseek/deepseek-v4.1-flash-1214，备用 openai 模型），用户自行注册 OpenRouter 账户并付费。依赖 Accessibility 与麦克风权限；支持英语与泰卢固语自动切换、即时指令绕过 AI、用户可随时语音打断。限制：默认模型为付费模型，需网络与 OpenRouter 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音驱动：读屏、决策并代为点击/输入/滚动，跨应用执行
- 通过 OpenRouter 接入模型，支持自定义模型 ID 与主备双模型
- 即时命令（home/back/scroll 等）不经 AI 直接执行
- 英语与泰卢固语自动切换，离线可执行部分语音指令

## 适用场景

- 语音让手机代发消息、导航、分屏等跨应用操作
- 边看视频边用语音滚动/控制手机
- 只用一句话打开应用并完成搜索

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: SpaceJump is a voice-driven AI agent that operates your Android phone in real time. Tap
> L65: **What it is:** SpaceJump doesn't run its own AI servers. It uses AI models through
> L99: SpaceJump uses Android's **Accessibility** permission to read what's on the screen and to tap

## 星数曲线

```mermaid
xychart-beta
    title "ManiraM-1/spacejump 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 45
    line [19, 25, 32, 34, 36, 37, 39, 42, 43, 43]
```

2026-12-21 19 → 2027-01-01 43（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c3c81a37ec03` · [字段定义](../../DATASET.md)*
