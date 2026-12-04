# elevenlabs/elevenlabs-flutter

⭐ 42 · Dart · MIT · 推送 2026-11-26 · [GitHub](https://github.com/elevenlabs/elevenlabs-flutter) · [官网](https://elevenlabs.io) · 组织维护

**给 Flutter 开发者接入 ElevenAgents 语音对话会话的官方 SDK**

ElevenLabs 官方 Flutter SDK，封装与 ElevenAgents 的实时双向语音会话：通过 LiveKit WebRTC 传输音频，支持文本消息、会话状态回调、响应评分反馈、客户端工具注册（供 agent 调用设备端函数）以及按会话覆盖配置。公共 agent 用 agent ID 启动会话，私有 agent 需后端用 API key 生成会话令牌。支持自定义端点的区域部署（数据驻留），平台支持 Android API 21+ 与 iOS 13+。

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

- 基于 LiveKit WebRTC 的实时全双工语音流
- 客户端工具注册机制：agent 可调用设备端函数
- ChangeNotifier 响应式状态管理与细粒度事件回调
- 自定义端点支持区域部署与数据驻留

## 适用场景

- 在 Flutter 应用中集成与 ElevenLabs agent 的语音对话
- 让 agent 调用手机端能力（如获取定位）完成设备侧操作
- 需要区域端点部署以满足数据驻留要求的语音应用

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: Official Flutter SDK for ElevenAgents. Build voice-enabled applications with real-time bidirectional audio communica
> L14: - **Client Tools** - Register device-side functions that agents can invoke
> L122: For private agents, generate a conversation token from your backend and pass it to the SDK:

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-flutter 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-16", "2026-12-04"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-01 39 → 2026-12-04 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `74958d648531` · [字段定义](../../DATASET.md)*
