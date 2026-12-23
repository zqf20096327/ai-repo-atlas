# jaggerjack61/OpenCodeMobile

⭐ 21 · Kotlin · MIT · 推送 2026-11-15 · [GitHub](https://github.com/jaggerjack61/OpenCodeMobile) · [官网](https://github.com/jaggerjack61/OpenCodeMobile/releases/latest) · 个人维护

**OpenCode Go 的原生 Android 聊天客户端：手机上与多模型对话**

用 Kotlin 与 Jetpack Compose 编写的 OpenCode Go 原生 Android 客户端，通过其 OpenAI 兼容 chat completions 端点流式对话。功能含 Markdown 流式渲染、从服务端拉取并缓存的实时模型列表（含免费模型筛选）、按聊天的 thinking effort 设置、可展开的推理与工具步骤、联网搜索（Brave 回退 DuckDuckGo，无需搜索 API key）、可选沙箱 shell 工具、图像/音频附件、用量面板与重置倒计时。API key 用 Android Keystore 加密。使用需 Android 8.0+ 及 OpenCode Go/Go Plus 订阅与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenCode Go 拉取实时模型列表并缓存，支持 Free/Images/Thinking 筛选
- 流式 Markdown 渲染与可展开的 Thought/Searched/Ran 步骤
- web_search 工具无需搜索 API key，Brave Search 回退 DuckDuckGo
- API key 经 Android Keystore 加密，对话仅保存在本机

## 适用场景

- 在手机上通过 OpenCode Go 订阅与 GLM、Kimi、DeepSeek 等模型对话
- 跟踪自己套餐的 5 小时/周/月用量与重置时间
- 让模型联网搜索并引用来源后作答

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A native Android client for OpenCode Go.**
> L4: Chat with GLM, Kimi, DeepSeek, Qwen, MiniMax and more from your phone, in the same monochrome, monospace style as Op
> L252: - Chats are sent to `POST {baseUrl}/chat/completions` with `stream: true`, and parsed as server-sent events.

## 星数曲线

```mermaid
xychart-beta
    title "jaggerjack61/OpenCodeMobile 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-24 17 → 2026-12-23 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `382f4774e4d8` · [字段定义](../../DATASET.md)*
