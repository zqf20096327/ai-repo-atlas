# joungminsung/OpenPhoneUse

⭐ 107 · Kotlin · MIT · 推送 2026-12-08 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 组织维护

**让 AI agent 替你操作 Android 手机的开源应用**

开源 Android 应用，通过无障碍服务读取屏幕树与截图，将压缩后的屏幕信息发送给用户选择的模型，由模型返回 tap、type_text、scroll 等工具调用并在手机上执行，全程无需 PC、root、ADB 或 Shizuku。每次操作前重新校验实时屏幕，带风险标签与确认卡片机制（支付/安全/删除/发送前询问），密码交给用户输入。支持 ChatGPT 账号登录或 OpenAI/Claude/Grok/Gemini API key 及 OpenAI 兼容服务器。要求 Android 11 及以上。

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

- 无障碍树 + Set-of-Mark 截图双通道读取屏幕，游戏/地图等绘制内容也可操作
- RiskGuard 与风险标签强制确认：支付、安全设置、批量删除、发送前询问，密码永不代输
- 支持 ChatGPT 套餐登录或任意 OpenAI 兼容服务器（OpenRouter、Groq、Ollama 等）
- delegate 工具可将重复性子任务交给轻量辅助模型，主循环用 Kotlin 自研、不依赖 agent 框架

## 适用场景

- 用自然语言让 AI 帮长辈调大字体、设置闹钟等日常手机操作
- 跨多个应用串联任务（查日落时间并提前设闹钟、比价三家商店）
- 在 Chrome 中填表单、查资料并让 agent 给出带来源的回答

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **OpenPhoneUse is an open-source Android app that lets an AI agent operate your phone like a person: it reads the sc
> L33: - **Uses your model.** Your ChatGPT plan, an OpenAI API key, Claude, Grok, Gemini, or any OpenAI-compatible server 

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5 --> 106
    line [13, 15, 18, 20, 22, 23, 25, 29, 32, 34, 38, 42, 46, 49, 54, 58, 65, 69, 75, 79, 87, 92, 98, 98]
```

2026-11-12 13 → 2026-12-08 98（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1327bb027192` · [字段定义](../../DATASET.md)*
