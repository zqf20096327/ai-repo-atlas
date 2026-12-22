# big-biboba/Twitch-AI-Translator

⭐ 4 · Python · 推送 2026-12-14 · [GitHub](https://github.com/big-biboba/Twitch-AI-Translator) · 个人维护

**Twitch 直播实时翻译配音 Chrome 扩展：语音转写、翻译、克隆配音与字幕**

Chrome 扩展加本地 FastAPI 后端组成的系统：扩展缓冲视频并叠加本地播放器，后端用 Streamlink/FFmpeg 拉流解码音频，经 Silero VAD 与 Faster-Whisper 转写、LLM 端点翻译、外部 OmniVoice 兼容 TTS 服务合成俄语配音，支持按说话人自动克隆声音与多说话人 diarization。面向想听目标语言（默认俄语）直播的用户。要求 Windows、NVIDIA CUDA GPU、自备 OpenAI 兼容翻译 API key，并自行运行 TTS 服务； README 未提供打包安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时流水线：VAD→Whisper 转写→LLM 翻译→TTS 合成配音与字幕
- 自动克隆：按说话人收集干净片段，经 Fast-DPDFNet 降噪与声纹校验后注册
- 多说话人 diarization（Nemotron/WeSpeaker/YAMNet），最多 8 个说话人
- 可拖拽字幕、语速自适应与手动同步偏移

## 适用场景

- 观看外语 Twitch 直播时听俄语配音并看字幕
- 多说话人直播中为不同说话人分配不同克隆声音
- 本地化运行整套语音翻译流水线并自定义翻译端点

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: Watch a live Twitch channel with translated speech and draggable subtitles. The Chrome extension buffers video while
> L9: - Windows, Chrome, an NVIDIA GPU with CUDA, Git and FFmpeg on PATH. Use uv or Python 3.11 with pip. Install Node.js 
> L10: - An OpenAI-compatible translation endpoint and your own API key. The backend sends recognized text and translation
> L11: - A separately operated HTTP service compatible with OmniVoice. Download the TTS weights and run the service yourse

## 星数曲线

```mermaid
xychart-beta
    title "big-biboba/Twitch-AI-Translator 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9945db915ade` · [字段定义](../../DATASET.md)*
