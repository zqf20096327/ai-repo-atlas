# pluja/anysub

⭐ 3,118 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/pluja/anysub) · 个人维护

**本地自托管的音视频转字幕 Web 应用**

Anysub（原 Whishper）是一个自托管 Web 应用：上传音视频后由 Whisper 或 Parakeet 模型在本地转写为字幕，可在带波形时间线的编辑器中修改文本与时间点，导出 SRT、WebVTT、LRC、纯文本或 JSON。支持词级时间戳、自动保存、可搜索库与管理页面。通过 Docker Compose 部署，需 Linux x86-64/ARM64；GPU 可选，也支持 OpenAI/Groq 等外部转写服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper tiny 到 large-v3-turbo 或 Parakeet 模型本地转写
- 带波形时间线的字幕编辑器，含过快/过长/重叠警告
- 支持 NVIDIA GPU、Vulkan（AMD/Intel GPU）或纯 CPU 转写
- 可配置 OpenAI、Groq 等外部转写服务，无需 GPU

## 适用场景

- 把自己的录音和视频在本地转成字幕
- 编辑修正字幕文本与时间点后导出多种格式
- 长时间音频上传转写（支持断点续传）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Anysub (formerly Whishper) makes subtitles from audio and video. Upload a recording, let Whisper transcribe it, then
> L9: - Transcription with Whisper, from the `tiny` model to `large-v3-turbo`, or with Parakeet, several times faster on a

## 星数曲线

```mermaid
xychart-beta
    title "pluja/anysub 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3105 --> 3121
    line [3106, 3107, 3106, 3107, 3110, 3112, 3114, 3115, 3116, 3118, 3119, 3120, 3117, 3118, 3118]
```

2026-11-19 3,106 → 2026-12-18 3,118（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `78cd1bb468a0` · [字段定义](../../DATASET.md)*
