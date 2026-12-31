# oskar26/hain

⭐ 14 · Kotlin · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/oskar26/hain) · 个人维护

**Android 端完全本地运行的隐私 AI 聊天助手**

面向 Android 10+ 的开源（GPL-3.0）本地 AI 聊天助手，模型在手机端运行，无需账号、云端或 API key，聊天记录加密存储在设备上。功能覆盖流式 Markdown 回答、多模型切换（默认 LFM3 1.7B，8GB 内存可选 4B 模型）、离线 Wikipedia 包、工具调用（天气、计算器、网页搜索）、RSS 新闻阅读与每日简报、网络日志审计。开发者模式支持加载自定义 GGUF 模型。状态为 alpha，版本间可能丢失聊天与设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- AI 完全在设备端运行，飞行模式可用，无账号无云端
- 聊天加密存储，工具请求经统一网络门并留 7 天日志
- 离线 Wikipedia 包支持无网回答
- 开发者模式可加载自定义 GGUF 模型（Hugging Face）

## 适用场景

- 在手机上私密使用 AI 聊天，数据不出设备
- 离线查询 Wikipedia 与本地工具（计算/闹钟/日历）
- 阅读新闻并向 AI 提问文章内容做摘要解释

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: A private AI assistant for Android that runs entirely on your phone.
> L28: Hain is a chat assistant like ChatGPT, except the AI lives **on your phone** instead of in a data centre. Your ques
> L70: |🧠 Choose the brain|Tap "Hain · On this phone" at the top: a small frosted menu lists the brains on your phone with

## 星数曲线

```mermaid
xychart-beta
    title "oskar26/hain 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 15
    line [10, 11, 13, 14, 14]
```

2026-12-21 10 → 2026-12-31 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5c3a528d95d` · [字段定义](../../DATASET.md)*
