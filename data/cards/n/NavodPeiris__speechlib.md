# NavodPeiris/speechlib

⭐ 268 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NavodPeiris/speechlib) · 个人维护

**统一说话人分离、识别与转写的 Python 管线库，生成带人名时间戳的文稿**

Python 库，将说话人分离、说话人识别与转写整合为单一管线，输出含说话人姓名与时间标签的 .txt/.json/.srt 文稿，并含音频预处理函数。默认安装不依赖 PyTorch：原生 ONNX 后端（NemotronDiarizer/EcapaRecognizer）搭配 faster-whisper；pyannote、SpeechBrain、openai-whisper、HuggingFace、AssemblyAI 后端经 extras 安装。支持流式转写（边分离边转写）、直播分离（四种延迟模式）、GPU 批量转写与多线程。需 Python 3.10+ 与 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一管线统一分离+识别+转写，输出带人名与时间标签的文稿
- ONNX 原生后端无 PyTorch、无需 Hugging Face token
- 流式转写与直播分离（0.32s–30.4s 延迟模式）
- GPU 下 faster-whisper 按批（默认 16 段）转写

## 适用场景

- 给访谈/会议录音生成带真实说话人姓名的文稿
- 从麦克风或通话流做实时说话人分离
- 为音频生成 SRT 字幕文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: Speechlib is a Python library that unifies speaker diarization, speaker recognition, and transcription into a single
> L28: `pip install speechlib` installs the pipeline, `FasterWhisperASR`, and the native ONNX diarizer and recognizer. It 
> L133: |`diarization_model`|`BaseDiarizer`|required|Diarization backend instance|

## 星数曲线

```mermaid
xychart-beta
    title "NavodPeiris/speechlib 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 266 --> 269
    line [268, 267, 268, 268]
```

2026-11-21 268 → 2026-12-20 268（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0b6db83847ac` · [字段定义](../../DATASET.md)*
