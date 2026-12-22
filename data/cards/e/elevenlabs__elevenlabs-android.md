# elevenlabs/elevenlabs-android

⭐ 32 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/elevenlabs/elevenlabs-android) · [官网](https://elevenlabs.io/) · 组织维护

**Android Kotlin 官方 SDK：接入 ElevenLabs Conversational AI 会话**

ElevenLabs 官方发布的 Android (Kotlin) SDK，用于在应用中接入其 Conversational AI 代理会话。支持两种传输：基于 LiveKit/WebRTC 的音频会话与无需麦克风权限的纯文本 WebSocket 会话；区分公共代理（客户端凭 agentId 获取 token）与私有代理（后端签发 conversationToken 或 signedUrl）。提供强类型事件回调（连接、消息、模式切换、转录、代理响应、中断、工具调用、反馈）与客户端工具注册机制。经 Gradle/Maven Central 分发，要求 Android 10 以上才能使用设备硬件音频处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频会话走 LiveKit/WebRTC，纯文本会话走 ConvAI WebSocket，无需 RECORD_AUDIO 权限
- 公共/私有代理三种凭据模式：agentId、conversationToken、signedUrl
- 客户端工具注册与未处理工具回调、点赞/点踩反馈、VAD 分数与实时音频电平
- 支持自定义 apiEndpoint/websocketUrl 与欧盟数据驻留区域配置

## 适用场景

- 在 Android 应用中嵌入语音对话代理并流式呈现转录与回复
- 为私有代理接入后端签发的会话令牌而不在设备上放 API key
- 注册客户端工具让云端代理调用设备本地能力

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Official ElevenAgents SDK for Android.
> L7: - Audio‑first, low‑latency sessions over LiveKit (WebRTC)
> L8: - Text‑only sessions over the ConvAI WebSocket (no LiveKit, no mic permission)

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-android 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-23 30 → 2026-12-22 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `57d2de693597` · [字段定义](../../DATASET.md)*
