# joungminsung/OpenPhoneUse

⭐ 257 · Kotlin · MIT · 推送 2026-12-21 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 个人维护 · 中文 README

**Android 手机 AI 代理：替你读屏、点按、输入完成手机任务**

一个开源（MIT）Android 应用，通过无障碍权限读取屏幕内容并代替用户执行点击、输入与切换应用，直到以自然语言下达的任务完成。模型由用户自选：可用 ChatGPT 订阅登录，或填入 OpenAI/Claude/Gemini/Grok 等 API key，也支持本地 Ollama（模型需支持 tool calling）。安装需 Android 11+，仅提供 APK 安装。安全机制包括支付与安全变更前强制确认、屏幕常驻 Stop 按钮、密码由用户自己输入；应用本身无服务器与账号，仅要求无障碍权限。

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

- 纯手机端运行：无需 PC、root 或 ADB
- 支付/删除/发送前确认，密码由用户输入，可随时停止
- Routine 支持按时间、地点、通知、设备或日历事件触发重复任务
- Skydive 模式可悬浮于任意应用上实时看屏对话操作（非官方，使用未公开的 OpenAI 连接）

## 适用场景

- 用一句话跨多个应用完成比价、查日落并设闹钟等任务
- 为长辈把手机字号显示调到最大并加粗
- 按通勤地点或时间自动触发静音等例行操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7:  OpenPhoneUse is a free, open-source Android app that lets an AI agent use your phone for you.
> L8:  Say what you want in plain words. It reads the screen, taps, types and moves between your apps until it is done.
> L141: ChatGPT, Claude, Gemini, Grok and services compatible with OpenAI's API, such as OpenRouter and Groq. It can also 

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 17 --> 278
    line [38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225, 239, 247, 257]
```

2026-11-23 38 → 2026-12-22 257（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f3ab22a43eef` · [字段定义](../../DATASET.md)*
