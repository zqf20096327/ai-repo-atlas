# UltraInstinct0x/vlc-auto-dub

⭐ 13 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/UltraInstinct0x/vlc-auto-dub) · 个人维护

**VLC 场景的本地 AI 视频配音与转录工具**

端到端视频配音流水线：提取音频→faster-whisper 转录（STT）→可选 NLLB-200 翻译→piper/espeak-ng 语音合成→按时间段对齐→合成新音轨并复用容器，默认不改动原文件，--in-place 以原子替换方式追加音轨。全流程本地运行，无 API key、无遥测；默认 CPU、tiny/large-v3 模型可选，Apple Silicon 经 mlx-whisper 走 GPU；可复用内嵌字幕跳过转录，Argos 打包按需安装，LibreTranslate HTTP 后端为未测试代码路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 STT+翻译+TTS 全流程配音，无需 API key，媒体不外传
- 可复用内嵌文本字幕跳过转录（示例从约 2 分钟降至约 12 秒）
- --in-place 原子替换，保留全部原始轨道并按 ISO 639-2 标注语言
- AudioSet 分类器（MIT AST）在语音间隙写入 [laughter]/[music] 等声音标签

## 适用场景

- 把外语视频本地配音成目标语言并生成 SRT 字幕
- 为已有字幕的文件快速生成配音而无需重新转录
- 纪录片式保留原声的画外音混音（--original-volume）

## 场景标签

`语音合成` `语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Dubs a video file end to end: extract audio → transcribe (STT) → **optional
> L13: Everything runs locally. The default path is **fully local and
> L23: - **Transcription** with `faster-whisper`

## 星数曲线

```mermaid
xychart-beta
    title "UltraInstinct0x/vlc-auto-dub 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 12, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `cb26b90a7103` · [字段定义](../../DATASET.md)*
