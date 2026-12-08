# murf-ai/murf-python-sdk

⭐ 109 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/murf-ai/murf-python-sdk) · [官网](https://murf.ai/api/docs) · 组织维护

**Murf 文本转语音 API 的 Python SDK：生成语音文件与流式音频**

封装 Murf TTS API 的官方 Python 客户端：提供两种模型通道——Streaming（Falcon 2.1）面向实时语音代理与对话式 AI，宣称首音频延迟低于 100ms；Synthesize（Gen 2）生成带风格、停顿、时长与变体控制的录音棚级配音文件，结果以 URL 形式提供并保留 72 小时下载。覆盖 150+ 声音、35 种语言、20+ 说话风格，支持音调、语速、区域与发音自定义，输出 MP3/WAV/FLAC/PCM 等格式。提供同步与异步客户端、自动重试（指数退避，默认 2 次）、超时配置与自定义 httpx 客户端。流式播放需额外安装 pyaudio。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Streaming（Falcon 2.1）与 Synthesize（Gen 2）两类 TTS 通道
- 150+ 声音、35 种语言、20+ 说话风格，支持音调/语速/发音自定义
- 同步 Murf 与异步 AsyncMurf 双客户端
- 自动重试（指数退避）、超时配置、可自定义 httpx 客户端

## 适用场景

- 为语音代理和对话式 AI 接入实时低延迟语音流
- 批量生成多语言配音文件用于视频或播客
- 按模型查询可用声音目录并自定义发音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: The Murf Python SDK integrates with the Murf API for text-to-speech. Murf offers two TTS models:
> L15: - **Streaming (Falcon 2.1):** Real-time, low-latency speech for conversational AI and voice agents (time-to-first-a

## 星数曲线

```mermaid
xychart-beta
    title "murf-ai/murf-python-sdk 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-11-08 109 → 2026-12-08 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5457899f1195` · [字段定义](../../DATASET.md)*
