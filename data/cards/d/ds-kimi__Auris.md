# ds-kimi/Auris

⭐ 45 · C++ · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ds-kimi/Auris) · [官网](https://discord.gg/tnYU8DnkCe) · 个人维护

**Garry's Mod 服务器的实时语音转文字模块**

通过进程内 SV_BroadcastVoiceData detour 捕获玩家语音，解码 Opus 音频后用 whisper.cpp 或 sherpa-onnx 模型实时转录，以 Auris_Transcription 钩子将结果交给子模块插件处理。默认静默不做事，行为由子模块决定；支持本地 whisper.cpp 与远程 OpenAI 两种后端、Silero VAD 语音活动检测、capture-only 模式，以及 32/64 位、CPU/GPU 构建。Windows 提供源码构建流程，模型文件需单独下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获玩家语音并解码 Opus，经 whisper.cpp/onnx 实时转录
- 子模块通过 Auris_Transcription 钩子接收文本与 PCM 音频
- 支持本地（whisper.cpp/ONNX）与远程（OpenAI API）双后端
- Silero VAD 跳过无语音片段以节省 CPU

## 适用场景

- 在 GMod 服务器上实时转录玩家语音为字幕
- 将语音转录结果转发到 Discord 或服务器日志
- 仅捕获语音音频供回放类插件使用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: Captures player voice chat via an in-process `SV_BroadcastVoiceData` detour, decodes Opus audio, and transcribes it
> L153: Auris has two transcription backends. Both fire the same `Auris_Transcription` hook with identical arguments, so s

## 星数曲线

```mermaid
xychart-beta
    title "ds-kimi/Auris 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-30", "2026-12-15", "2026-12-17", "2026-12-21"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-22 41 → 2026-12-21 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08e4fd958093` · [字段定义](../../DATASET.md)*
