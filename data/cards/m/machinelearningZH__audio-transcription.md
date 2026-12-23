# machinelearningZH/audio-transcription

⭐ 103 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/machinelearningZH/audio-transcription) · 组织维护

**本地音频/视频转写工具，含说话人分离与 HTML 编辑器**

由苏黎世州行政部门开发的自托管转写应用：基于 Whisper v3 large 模型对音频/视频文件转写，使用 pyannote 做说话人分离，支持热词自定义词表，转写结果可在独立 HTML 编辑器中对照音视频同步编辑，并导出 TXT/SRT/HTML。提供 REST API 供程序化上传、查询进度与下载结果，可选启用本地 llama-cpp-python 模型做摘要。需 CUDA GPU（建议 8GB 以上 VRAM）、NVIDIA 驱动、ffmpeg 与 Hugging Face token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper v3 large 本地转写，支持瑞士德语等语言
- pyannote 说话人分离与热词自定义词表
- 独立 HTML 编辑器：音视频同步编辑、说话人命名、SRT/TXT/HTML 导出
- REST API 上传/状态查询/结果下载，可选 API key 认证

## 适用场景

- 将会议或录音文件批量转写为文字稿
- 转写视频并导出 SRT 字幕
- 在 HTML 编辑器中校对并标注说话人
- 通过 API 把转写能力接入自有应用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L2: **Transcribe any audio or video file. Edit and view your transcripts in a standalone HTML editor.**
> L111: TranscriboZH provides a REST API that allows you to programmatically upload files for transcription, check their s
> L202: This application provides advanced transcription capabilities for confidential audio and video files using the sta

## 星数曲线

```mermaid
xychart-beta
    title "machinelearningZH/audio-transcription 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 101 --> 104
    line [103, 102, 103, 103]
```

2026-11-24 103 → 2026-12-23 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6b15150371bb` · [字段定义](../../DATASET.md)*
