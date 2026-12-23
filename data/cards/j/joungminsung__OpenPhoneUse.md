# joungminsung/OpenPhoneUse

⭐ 263 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 组织维护

**Android 上的开源 AI 手机代理：读屏、点击、输入代替你操作手机**

一款 MIT 许可的免费 Android 应用（Android 11+），通过无障碍权限读取屏幕并代替用户点击、输入、切换应用，以自然语言完成任务，无需 PC、root 或 ADB。安全机制包括支付/删除/发送前确认、Stop 按钮、密码由用户输入。模型可选 ChatGPT 登录或 API key，含 OpenRouter、Groq 及手机端本地服务器（如 Ollama），模型需支持工具调用；安装 APK 时可能需临时关闭 Play Protect。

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

- 通过无障碍权限直接操作任意已安装应用的界面
- 支付、删除、发送前强制确认，密码由用户手动输入
- 支持 ChatGPT 登录或多家服务 API key，可接手机端本地模型服务器
- Routines 例行任务：按时间、地点、通知、设备或日历事件触发

## 适用场景

- 用一句话让手机自动比较多家商店价格
- 为家人配置手机的大字体和无障碍设置
- 按地点或时间自动执行静音等例行操作
- 查信息后直接代为完成设置动作（如按日落时间设闹钟）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  OpenPhoneUse is a free, open-source Android app that lets an AI agent use your phone for you.
> L8:  Say what you want in plain words. It reads the screen, taps, types and moves between your apps until it is done.
> L150: ChatGPT, Claude, Gemini, Grok and services compatible with OpenAI's API, such as OpenRouter and Groq. It can also 

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16 --> 285
    line [38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225, 239, 247, 257, 263]
```

2026-11-24 38 → 2026-12-23 263（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e4c8f138876b` · [字段定义](../../DATASET.md)*
