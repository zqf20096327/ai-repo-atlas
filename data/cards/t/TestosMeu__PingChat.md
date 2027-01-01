# TestosMeu/PingChat

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TestosMeu/PingChat) · 个人维护

**为本地 LLM 角色扮演提供微信风格手机聊天与面对面世界的前端**

本地运行的移动优先角色扮演消息应用：将 SillyTavern 角色卡导入为手机联系人，支持私聊、群聊（@提及、引用回复）、角色间秘密私信的 Spy Mode，以及 Office 等面对面叙事场景的 World 标签页。通过 OpenAI 兼容 API 连接本地 LLM 后端，内置滚动长期记忆、关键词触发 Lorebook、隔离会话存档，以及 0 VRAM 的 Edge TTS 语音条。数据存储在本地 state.json，PC 与手机通过局域网 Wi-Fi SSE 同步。MIT 许可，无账户与云端依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持导入 SillyTavern V2/V3 角色卡，多气泡流式聊天与拟真打字延迟
- 严格按角色隔离跨聊天记忆，支持角色间秘密 DM 与自动建群等指令
- 滚动长期记忆压缩旧消息为要点，Lorebook 关键词触发与每角色可见范围
- PC 与手机本地 Wi-Fi 下 PWA 实时同步，内置 Edge TTS 语音条

## 适用场景

- 在本地 LLM 上让多个角色互发消息并保持 24/7 自主生活
- 用手机在同一 Wi-Fi 下随时与本地角色继续对话
- 把 SillyTavern 角色卡变成一个带群聊和面对面场景的持续世界

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9:  A standalone, mobile-first WeChat-style RP messenger + In-Person World for local LLMs.
> L85: PingChat uses the standard OpenAI-compatible `/v1/chat/completions` API and works out of the box with:
> L137: This is my first open-source project, built because I wanted characters to feel genuinely alive 24/7. If you enjoy

## 星数曲线

```mermaid
xychart-beta
    title "TestosMeu/PingChat 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b4c5562e0c87` · [字段定义](../../DATASET.md)*
