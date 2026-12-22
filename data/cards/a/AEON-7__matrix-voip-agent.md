# AEON-7/matrix-voip-agent

⭐ 22 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/AEON-7/matrix-voip-agent) · 个人维护

**Matrix 用户可通过 WebRTC 语音/视频通话直接与 AI 对话**

Headless 的 Matrix VoIP 代理：自动接听并发起 Matrix WebRTC 语音与视频通话，音频经 PipeWire 桥接到 LLM 管线，链路为本地 STT（whisper.cpp 或 qwen3-asr-server）+ LLM 推理 + 本地或云端 TTS，实测全合成回复约 1–4 秒。视频模式下从 VP8 帧采样到内存 JPEG 环形缓冲，向具备视觉能力的 LLM 提供 look 工具读取实时画面。面向自托管 Matrix 服务器的使用者，需 TURN 服务器与 Linux 主机；支持多实例多人格部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动接听/发起 Matrix WebRTC 语音与视频通话，经 PipeWire 桥接音频
- 本地 STT+LLM+TTS 管线，支持流式 TTS 与逐句分块合成
- 视频模式：VP8 帧采样进内存环形缓冲，LLM 用 look 工具按需取帧
- 多实例多人格：每个 Matrix 房间可配独立 bot、提示词与音色

## 适用场景

- 在 Matrix 房间里打电话与 AI 实时语音对话
- 视频通话中让 AI 描述摄像头画面内容
- 为不同房间部署不同人格与音色的语音 bot

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Headless Matrix WebRTC voice **and video** call agent. Auto-answers (and initiates) Matrix VoIP calls with real-time
> L7: Call your AI agent from any Matrix client. The agent hears you, thinks, and talks back — in ~4 seconds with the whis

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/matrix-voip-agent 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-14", "2026-12-22"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `3236ce1fcb59` · [字段定义](../../DATASET.md)*
