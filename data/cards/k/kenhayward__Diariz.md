# kenhayward/Diariz

⭐ 12 · C# · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/kenhayward/Diariz) · 个人维护

**自托管多人会议转写平台：说话人标注、摘要与对话**

自托管的多用户语音/会议转写平台：浏览器或系统音频录制并流式上传服务器，服务端用 WhisperX 做词级时间戳转写与 pyannote 说话人分离，SpeechBrain ECAPA 声纹跨录音识别说话人，可自动生成摘要与会称纪要，并支持用自带 OpenAI 兼容 LLM 对转写内容聊天与提取行动项。支持日历会议一键录制、循环会议关联与文件上传（音频/视频抽取）。面向需要在本机服务器处理会议音频的个人与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端 WhisperX 词级转写 + pyannote 说话人分离
- SpeechBrain ECAPA 声纹注册与跨录音说话人识别，含 GDPR 式删除
- 可接入自有 OpenAI 兼容 LLM 做摘要、行动项与转写问答
- 录制边录边流式上传，支持日历会议与定时自动停止

## 适用场景

- 录制会议并生成说话人标注的可编辑转写稿
- 用本地大模型对会议纪要提问与提取行动项
- 跨多次录音识别同一说话人并管理人脉目录

## 场景标签

`语音识别` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: (mic or system audio), transcribe it server-side with **speaker diarization** and word-level timestamps,
> L31: |**Transcribe & diarize**|Server-side WhisperX (large-v3, word-level timestamps) + pyannote speaker diarization; sp

## 星数曲线

```mermaid
xychart-beta
    title "kenhayward/Diariz 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `f03d8bf6d000` · [字段定义](../../DATASET.md)*
