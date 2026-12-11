# emiliioaguirre/youtube-live-tts

⭐ 57 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/emiliioaguirre/youtube-live-tts) · 个人维护

**把 YouTube 直播聊天实时朗读出来的 TTS 工具**

面向主播的直播工具：监控 YouTube 直播聊天消息，调用 ElevenLabs API 将消息合成为语音并从默认音频设备实时播放，支持自定义朗读模板、消息队列防重叠、按用户冷却与长度限制的防刷屏机制。提供 Web 仪表盘配置与监控，支持英/西双语界面与深浅色主题。前后端分离架构（FastAPI + Next.js），跨 Windows/macOS/Linux 运行，需用户自备 ElevenLabs API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时监控 YouTube 直播聊天并经 ElevenLabs API 合成语音朗读
- 消息队列防音频重叠，按用户冷却与长度限制的防刷屏机制
- 浏览器仪表盘配置监控，自定义 "{author} says: {message}" 模板
- 跨平台（Windows/macOS/Linux），支持英语与西班牙语界面

## 适用场景

- 直播时不想手动读弹幕，让 AI 语音代读观众消息
- 外语直播中用西语/英语语音朗读聊天
- 为主播设置个性化的朗读模板与防刷屏规则

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Let your chat speak for itself. Real-time text-to-speech for YouTube live streams, powered by ElevenLabs.
> L19: - **AI-powered voices:** High-quality TTS with ElevenLabs API
> L82: 4. Press **Start**. Chat messages are read aloud through your default audio device.

## 星数曲线

```mermaid
xychart-beta
    title "emiliioaguirre/youtube-live-tts 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-30", "2026-12-02", "2026-12-11"]
    y-axis "stars" 55 --> 59
    line [56, 58, 57, 57]
```

2026-11-12 56 → 2026-12-11 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `eacc984ed0f3` · [字段定义](../../DATASET.md)*
