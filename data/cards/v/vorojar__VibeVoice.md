# vorojar/VibeVoice

⭐ 29 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/vorojar/VibeVoice) · 个人维护 · 中文 README

**本地运行的 AI 有声书工作室：多角色 TTS 与逐句情感控制**

基于 Qwen3-TTS 模型的开源有声书生成工具：提供预设音色、3 秒参考音频克隆、自然语言描述设计音色三种发声模式；逐句设置语音与情感指令；集成 Qwen3-4B 自动识别文本中的角色与情绪并一键分配音色。音频侧含 Demucs 人声提取、Silero VAD 静音裁剪、wetext 文本规范化、-16 LUFS 响度归一化等可选依赖管线。FastAPI 服务加浏览器 Web UI，支持 REST API、SRT 字幕与 MP3 导出。需 CUDA GPU（8GB+ VRAM）或 Apple Silicon，完全本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种发声模式：9 个预设音色、3 秒音频克隆、自然语言音色设计
- 逐句独立设置音色与情感指令，支持多角色混声生成
- Qwen3-4B 自动角色/情绪分析并一键分配音色
- REST API 与 Web UI，支持 10 种语言

## 适用场景

- 把小说转成多角色有声书，旁白与对话用不同音色
- 克隆特定声音来朗读自制文本
- 本地离线批量生成字幕与语音用于视频制作

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: **Open-source AI audiobook studio** — a free, local alternative to ElevenLabs.
> L52: Powered by Qwen3-4B, automatically identifies characters and emotions in text. Character panel with one-click voice
> L117: - CUDA-compatible GPU (recommended 8GB+ VRAM), or macOS Apple Silicon (M1/M2/M3)

## 星数曲线

```mermaid
xychart-beta
    title "vorojar/VibeVoice 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-29"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-30 28 → 2026-12-29 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa9a7bcd51ed` · [字段定义](../../DATASET.md)*
