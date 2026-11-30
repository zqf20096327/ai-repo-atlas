# zeekk0/OpenSakura

⭐ 103 · Python · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/zeekk0/OpenSakura) · [官网](https://www.mekahime.com/sakura) · 个人维护

**面向个人用户的开源 3D 语音 AI 陪伴原型，可本地或云端运行**

以网页（three.js VRM 虚拟形象）或 Discord（未完成）形式运行的 AI 陪伴原型，链路为本地 SenseVoiceSmall 语音识别、LLM 大脑（OpenRouter 或 Ollama）、本地 GPT-SoVITS 语音合成，并带 26 种情绪状态、好感度与按用户记忆驱动的动作链。提供全本地（免费、需 NVIDIA GPU 约 16 GB VRAM）、半本地（OpenRouter + 本地语音）、纯文本在线三种运行方式；作者声明这是遗留原型，不代表其最新技术。语音模式支持 Windows 10/11（Linux/macOS 未测试），纯文本模式跨平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- STT/TTS 本地运行（SenseVoiceSmall 与 GPT-SoVITS 修改版），LLM 可选 OpenRouter 或 Ollama
- 26 种情绪状态、好感度与按用户记忆驱动 26 个 VRM 动作
- 三种运行模式：全本地免费、半本地、纯文本在线
- setup_tts.py 安装语音模型前需接受 18+ 个人用途许可

## 适用场景

- 在网页里用麦克风与 3D 虚拟形象进行实时语音对话
- 想完全不联网、不上传数据地在本地 GPU 上运行陪伴 AI
- 只用 OpenRouter key 在无 GPU 机器上进行文字聊天

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: Sakura is MekaHime's first prototype companion — a mood, a memory, a voice and a body —
> L27:  you ──mic──▶ STT (MekaHime-modified SenseVoiceSmall, local) ──▶ Sakura brain ──▶ TTS (MekaHime build of GPT-SoVITS
> L37: |`sakura/`|the brain (FastAPI). `brain.py` emotion / favorability / memory + actor prompt, `llm.py` OpenRouter ⇄ Ol

## 星数曲线

```mermaid
xychart-beta
    title "zeekk0/OpenSakura 星数(近 17 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 24 --> 110
    line [31, 53, 60, 64, 65, 72, 96, 97, 98, 99, 100, 99, 100, 101, 102, 103, 103]
```

2026-10-26 31 → 2026-11-30 103（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `44a02d1d3394` · [字段定义](../../DATASET.md)*
