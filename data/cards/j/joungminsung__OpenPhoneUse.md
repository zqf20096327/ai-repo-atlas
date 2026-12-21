# joungminsung/OpenPhoneUse

⭐ 247 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 个人维护

**用 AI 替你在 Android 手机上操作的免 root agent 应用**

免费开源的 Android 应用（Kotlin/Jetpack Compose，MIT 许可），通过无障碍权限读取屏幕并代替用户点击、输入、切换应用，以自然语言完成比价、改设置、设闹钟、下单等任务。可接入 ChatGPT 登录或多家服务的 API key，也可用 OpenAI 兼容服务或手机本地的 Ollama 模型服务器，要求模型支持 tool calling。安全机制：付款与安全变更前强制确认、可随时停止、密码由用户手动输入；无自有服务器与账号。需 Android 11+，通过 GitHub Releases 下载 APK 安装，不上架 Google Play。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过无障碍权限操作既有应用，无需 PC、root、ADB 或 Shizuku
- 支持 ChatGPT/Claude/Gemini/Grok/OpenRouter/Groq 及 OpenAI 兼容 API 与本地 Ollama
- 付款/删除/发送前确认、Stop 常驻、密码由用户输入
- Routines 支持按时间/地点/通知/设备/日历触发重复任务

## 适用场景

- 让 AI 在多个购物 App 中比价并汇总结果
- 为长辈批量调大字体与显示设置
- 说一句话自动设日落前 30 分钟的闹钟
- 到达公司自动静音等条件触发例程

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7:  OpenPhoneUse is a free, open-source Android app that lets AI control your phone.
> L8:  Say what you want in plain words. It reads the screen, taps, types and moves between your apps until it is done.
> L125: OpenPhoneUse is a free, open-source Android app that lets an AI agent operate your phone. You describe a task in p

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13 --> 268
    line [34, 38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225, 239, 247]
```

2026-11-22 34 → 2026-12-21 247（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8144233bee9e` · [字段定义](../../DATASET.md)*
