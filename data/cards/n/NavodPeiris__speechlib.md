# NavodPeiris/speechlib

⭐ 271 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/NavodPeiris/speechlib) · 个人维护

**统一说话人分离、转录与识别的 Python 语音转写库**

Python 库，将说话人分离、说话人识别与转录统一到一个 pipeline，生成带真实说话人姓名与时间标签的转写文本，输出 .txt/.json/.srt。默认后端为 faster-whisper 加基于 ONNX Runtime 的 Nemotron 分离器与 ECAPA 识别器，无需 PyTorch；另有 pyannote、SpeechBrain、openai-whisper、Hugging Face、AssemblyAI 等可插拔后端，通过 extras 安装。支持 stream() 流式输出（首段约 2 秒返回）与 run() 整文件处理，CPU 或 GPU 运行，依赖 Python 3.10+ 与 ffmpeg。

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

- 参考录音匹配真实说话人姓名，替代 SPEAKER_XX 匿名标签
- stream() 流式转写，后台线程分离、并行 worker 转写、按序产出分段
- 原生后端运行于 ONNX Runtime，核心安装不含 PyTorch
- 通过 pip extras 可插拔 faster-whisper/OpenAI Whisper/Hugging Face/AssemblyAI/pyannote/SpeechBrain 后端

## 适用场景

- 为会议或访谈录音生成带说话人姓名与时间戳的转写文件
- 需要对多个说话人语音归属标注的场景
- 无 GPU 环境下在笔记本 CPU 上批量转写长音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8:  Speaker diarization, speaker recognition and transcription in one Python pipeline.
> L30: - **Pluggable.** Use faster-whisper, OpenAI Whisper, Hugging Face, AssemblyAI, pyannote or SpeechBrain, or bring yo

## 星数曲线

```mermaid
xychart-beta
    title "NavodPeiris/speechlib 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 266 --> 272
    line [268, 267, 268, 269, 271]
```

2026-11-24 268 → 2026-12-23 271（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c1fada8615a` · [字段定义](../../DATASET.md)*
