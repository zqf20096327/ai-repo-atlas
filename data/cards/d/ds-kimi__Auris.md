# ds-kimi/Auris

⭐ 45 · C++ · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ds-kimi/Auris) · [官网](https://discord.gg/tnYU8DnkCe) · 个人维护

**为 Garry's Mod 服务器提供实时语音转文字的平台模块**

通过进程内 SV_BroadcastVoiceData detour 捕获玩家语音，解码 Opus 音频后用 whisper.cpp（或 sherpa-onnx/远程 OpenAI 后端）实时转写，经 Silero VAD 与 worker pool 控制延迟与 CPU 占用。平台默认不执行任何动作，仅通过 Auris_Transcription hook 向子模块提供转写结果，由子模块决定用途。面向 GMod 服务器运营者；需自行编译 Windows 模块并下载模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获 Opus 语音并实时转写，结果通过 hook API 提供给子模块
- 本地 whisper.cpp（ACFT 模型）与 sherpa-onnx Zipformer/Moonshine/Parakeet 后端，另有远程 OpenAI 后端
- Silero VAD 跳过无语音片段，worker pool 与队列丢弃策略控制延迟
- 自带 auris-logger/auris-discord/auris-subtitles 三个社区子模块

## 适用场景

- 在 GMod 服务器上把玩家语音实时转成文字
- 开发子模块实现字幕、日志或转发到 Discord
- 128 人满员服务器上保持可用的转写延迟

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: Captures player voice chat via an in-process `SV_BroadcastVoiceData` detour, decodes Opus audio, and transcribes it
> L153: Auris has two transcription backends. Both fire the same `Auris_Transcription` hook with identical arguments, so s
> L171: Auris exposes a hook that any addon can listen to:

## 星数曲线

```mermaid
xychart-beta
    title "ds-kimi/Auris 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-30", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-19 41 → 2026-12-18 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ba0e83537bcb` · [字段定义](../../DATASET.md)*
