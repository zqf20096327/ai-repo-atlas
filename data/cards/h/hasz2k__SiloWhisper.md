# hasz2k/SiloWhisper

⭐ 6 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/hasz2k/SiloWhisper) · [官网](https://silowhisper.com) · 个人维护

**本地离线转录与会议纪要桌面应用：录音/系统音频转文字并用本地 LLM 总结**

开源（AGPL-3.0）桌面应用，将录音、视频、系统音频和麦克风输入经 whisper.cpp（whisper-rs）转成文字，摘要与行动项由内置 llama.cpp（llama-server）或本地 Ollama 上的 GGUF 模型生成，全程离线无云上传。硬件加速在 Linux/Windows 走 Vulkan（CPU 回退）、macOS 走 Metal，无需 CUDA/Python/PyTorch。提供实时字幕、说话人识别、历史/队列/词表、多格式导出（TXT/SRT/VTT/DOCX/PDF）。说话人识别与 AI 助手免费试用后需一次性付费的 Pro 解锁；模型在应用内下载管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- whisper.cpp 本地推理，Linux/Windows Vulkan、macOS Metal 加速，CPU 回退
- 内置 llama.cpp（GGUF：Qwen 2.5 3B/7B、Bielik 4.5B/11B），或连接本地 Ollama
- 系统音频+麦克风一键录制，说话人识别完全离线
- 内置模型管理器，下载/切换 Whisper GGML 模型（tiny 到 large-v3-turbo）

## 适用场景

- 会议/访谈/课程录音离线转文字并生成纪要
- 医疗、法务等不允许音频上云的场景做转录
- 在线会议实时字幕并翻译为波兰语/英语/德语
- 无网络环境下批量转录文件夹中的音视频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L37: SiloWhisper is an open-source desktop app for **offline transcription** and **meeting notes**. It turns recordings,
> L39: Most transcription tools send your recordings to someone else's server. SiloWhisper runs **whisper.cpp** (via `whis
> L62: |🤖 **Offline AI assistant**|**Summary**, **Decisions & action items** and **Text cleanup** for any transcript, stre

## 星数曲线

```mermaid
xychart-beta
    title "hasz2k/SiloWhisper 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-31 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7d5c5942bcb2` · [字段定义](../../DATASET.md)*
