# joungminsung/OpenPhoneUse

⭐ 168 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 个人维护

**让 AI 代理替你操作安卓手机的开源 App，免 PC 免 root**

OpenPhoneUse 是一个 Kotlin/Jetpack Compose 编写的 Android 应用：通过 AccessibilityService 读取无障碍树与截图（Set-of-Mark 标注），调用用户自选的模型 API 返回 tap/type/scroll/open_app 等工具调用，在手机本地执行，无需 PC、root、ADB 或 Shizuku。每次动作前重读屏幕校验，带风险标签与确认卡机制；付款、改安全设置、批量删除、发送消息等场景强制确认，密码交由用户输入。API 密钥经 Android Keystore 加密，无官方服务器。以 APK 分发，也可自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍树+截图双通道读屏，Set-of-Mark 编号定位可操作元素
- 动作前实时校验屏幕与风险标签，RiskyGuard 关键词兜底确认卡
- 支持 ChatGPT 账号登录或多家 API 密钥及 OpenAI 兼容服务器
- 计划清单、委托轻量模型、折叠屏双栏与远程 MCP 服务器

## 适用场景

- 用自然语言让手机自动完成设置、闹钟、通知管理等日常操作
- 跨多个 App 串联任务，如查天气后定时提醒
- 在浏览器内完成查价、填表等网页操作
- 给不想逐项操作的家人朋友代管手机任务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **OpenPhoneUse is an open-source Android app that lets an AI agent operate your phone like a person: it reads the sc
> L29: Ask in plain language, for example *"Get my phone ready for bed: turn on dark mode, set an alarm for 6:30 AM, and t
> L33: - **Uses your model.** Your ChatGPT plan, an OpenAI API key, Claude, Grok, Gemini, or any OpenAI-compatible server 

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 182
    line [23, 25, 29, 32, 34, 38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168]
```

2026-11-18 23 → 2026-12-17 168（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `123ecb4f256b` · [字段定义](../../DATASET.md)*
