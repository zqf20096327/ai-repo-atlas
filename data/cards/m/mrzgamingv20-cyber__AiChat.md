# mrzgamingv20-cyber/AiChat

⭐ 3 · Kotlin · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/mrzgamingv20-cyber/AiChat) · 个人维护

**安卓 BYOK AI 聊天客户端：直连多家提供商，密钥本地加密**

一个 Android 聊天客户端，用户自带 API key，消息从手机直接发送到所配置的提供商，无后端、无账号、无遥测。原生层为 Kotlin，界面以 HTML/CSS/JS 运行在加固的 WebView 中，通过单一 JSON 桥通信。支持流式回复、Markdown、本地 Room 历史、系统提示词/温度设置；API key 存于 EncryptedSharedPreferences 并对日志脱敏。需 JDK 17、Android SDK 35 从源码构建 APK 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开箱支持 OpenAI 兼容端点、Anthropic 与 Google Gemini
- API key 加密存储于 Android Keystore 支撑的 EncryptedSharedPreferences，Web 层不可读取
- 流式回复、Stop/重新生成/编辑重发，中断的回复保留部分文本
- 结构化错误提示覆盖 401/403/404/429/5xx/超时/DNS 等场景

## 适用场景

- 用自己的 API key 在手机上与多个 AI 提供商对话
- 搭配本地或局域网的 OpenAI 兼容服务（如 Ollama、LM Studio）使用
- 希望聊天历史与密钥只留在设备上的隐私敏感用户

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: AiChat is a small Android chat client that talks to AI providers **with your own
> L14: - **Bring your own key** — OpenAI-compatible endpoints, Anthropic and Google
> L103: For any OpenAI-compatible server (Ollama, LM Studio, vLLM, OpenRouter, a proxy)

## 星数曲线

```mermaid
xychart-beta
    title "mrzgamingv20-cyber/AiChat 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3bc491ff0322` · [字段定义](../../DATASET.md)*
