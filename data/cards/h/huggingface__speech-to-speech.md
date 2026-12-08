# huggingface/speech-to-speech

⭐ 13,971 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/huggingface/speech-to-speech) · 组织维护

**完全本地运行的低延迟开源语音对话代理框架**

基于开源模型组装的低延迟语音代理：默认管线为 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，四级联各线程独立运行、每级后端可通过 CLI 标志替换（README 列出约 30 个 STT/TTS/LLM 后端）。服务器以 WebSocket/WebRTC 实现 OpenAI Realtime 协议，面向 OpenAI Realtime API 的客户端可指向本机服务器。一条命令启动，无需 API key 与云服务，首次下载模型后可离线运行。声明已作为 Reachy Mini 机器人的对话后端在生产中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 5,65 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `speech-to-speech` 月下载 2,270
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API

## 能力要点

- 默认管线四级（VAD/STT/LLM/TTS），每级均有多个可替换后端
- 实现 OpenAI Realtime 协议（WebSocket/WebRTC），兼容 OpenAI Realtime 客户端与 Agents SDK、LiveKit Agents
- 按平台自动选择模型路径：macOS 用 MLX（16GB 统一内存），NVIDIA 需 24GB VRAM，其余走 CPU
- 可选组件含 viseme 输出与流式说话人分离（diarization）

## 适用场景

- 在本机搭建无需 API key 的语音对话助手
- 将现有 OpenAI Realtime 客户端切换到自托管服务器
- 为机器人（如 Reachy Mini）提供对话后端
- 为虚拟形象/机器人客户端生成口型同步数据

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: A low-latency voice agent built from open models that **runs entirely on your computer**. One command starts a conv
> L13: The default pipeline is **Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS**, and every stage is swappable. The s
> L108: 1. **Voice Activity Detection (VAD)**: Silero VAD detects speech boundaries and turn-taking.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/speech-to-speech 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13625 --> 14002
    line [13656, 13670, 13679, 13685, 13691, 13693, 13697, 13704, 13707, 13737, 13753, 13758, 13763, 13767, 13776, 13788, 13796, 13806, 13810, 13816, 13819, 13904, 13943, 13956, 13965, 13971, 13971]
```

2026-11-08 13,656 → 2026-12-08 13,971（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `bc3cce4fc5dc` · [字段定义](../../DATASET.md)*
