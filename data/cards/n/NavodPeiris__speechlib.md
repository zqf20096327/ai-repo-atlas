# NavodPeiris/speechlib

⭐ 275 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/NavodPeiris/speechlib) · 个人维护

**统一说话人分离、转录与识别的 Python 语音处理库**

将说话人分离、说话人识别与语音转录整合到单个 Python 流水线中，输出带真实说话人姓名与时间戳的转录文本，支持 .txt/.json/.srt 格式输出。默认使用基于 ONNX Runtime 的原生后端（Nemotron 分离器与 ECAPA 识别器），无需 PyTorch；支持 faster-whisper、OpenAI Whisper、Hugging Face、AssemblyAI、pyannote、SpeechBrain 等可插拔后端。提供 stream() 流式模式与 run() 整文件模式。安装需 Python 3.10+，ffmpeg 用于转换非 WAV 文件，GPU 路径需 CUDA 12 与 cuDNN 9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 说话人分离、识别与转录单一流水线，输出带真实说话人名的转录
- 原生后端基于 ONNX Runtime，核心安装不依赖 PyTorch
- stream() 流式输出，首段转录先于整文件处理返回
- 支持 faster-whisper/Whisper/Hugging Face/AssemblyAI/pyannote/SpeechBrain 多后端

## 适用场景

- 为会议、访谈音频生成带真实说话人名的带时间戳转录
- 生成 .txt/.json/.srt 格式的多说话人字幕
- 在 CPU 上对长对话音频做分离与转录
- 通过参考录音给每个说话人标注真实姓名

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8:  Speaker diarization, speaker recognition and transcription in one Python pipeline.
> L9:  Transcripts with real speaker names and timestamps, streamed as they are ready, on CPU or GPU.
> L31: - **Pluggable.** Use faster-whisper, OpenAI Whisper, Hugging Face, AssemblyAI, pyannote or SpeechBrain, or bring yo

## 星数曲线

```mermaid
xychart-beta
    title "NavodPeiris/speechlib 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 266 --> 276
    line [268, 267, 268, 269, 271, 272, 273, 274, 275, 275]
```

2026-12-03 268 → 2027-01-01 275（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3eefcaab8e4e` · [字段定义](../../DATASET.md)*
