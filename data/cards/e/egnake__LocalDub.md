# egnake/LocalDub

⭐ 10 · Python · MIT · 推送 2026-06-26 · [GitHub](https://github.com/egnake/LocalDub) · 个人维护

**本地实时为 YouTube 视频翻译配音的 Chrome 扩展**

由 Chrome 扩展和 Python 后端组成的实时配音工具：提取 YouTube 音频后经 FFmpeg 下载、Faster-Whisper 做语音识别（含 VAD 静音过滤）、Ollama 本地 LLM（Gemma2/Llama3）以 Temperature 0.0 和固定停止符做纯翻译、Edge-TTS 合成语音，前端用 HTML5 时间拉伸算法保持音高并同步画面。全部处理在本机完成，不调用云 API。支持目标语言为英语、土耳其语、德语、西班牙语、法语。安装需 Python 3.12、FFmpeg 和 Ollama，扩展以开发者模式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频提取、语音识别、LLM 翻译与语音合成全部本地执行
- Faster-Whisper 语音识别并带 VAD 静音帧过滤
- Zero-Drift HTML5 时间拉伸：翻译长度变化时保持音高并同步画面
- Ollama 管线以 Few-Shot、Temperature 0.0 与停止符约束为纯翻译

## 适用场景

- 为外语 YouTube 视频生成母语配音
- 不依赖云 API 在本地完成字幕翻译与语音合成
- 观看技术教学视频时保留英文术语并翻译解说

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: LocalDub is a powerful Chrome Extension and Python backend combo that translates and dubs YouTube videos into your n
> L27: - **Faster-Whisper:** The fastest and most accurate offline Speech-to-Text (ASR) AI. Includes an advanced Voice Act
> L28: - **Ollama (Gemma2 / Llama3):** A strictly lobotomized local LLM pipeline. It utilizes Few-Shot completion promptin

## 星数曲线

```mermaid
xychart-beta
    title "egnake/LocalDub 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8c0afcb1b75e` · [字段定义](../../DATASET.md)*
