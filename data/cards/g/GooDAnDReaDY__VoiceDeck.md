# GooDAnDReaDY/VoiceDeck

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/GooDAnDReaDY/VoiceDeck) · [官网](https://voicedeck.dev) · 个人维护

**Windows/Linux 离线语音输入工具：本地识别、翻译与文本润色**

基于 Rust、Tauri 2 与 transcribe.cpp 的桌面应用，按全局快捷键将语音转为文本并粘贴到任意应用的光标处，支持麦克风与系统音频采集转录、本地翻译（OPUS-MT/M2M100/NLLB）和 llama.cpp 文本润色。内置 80 个 ASR 模型目录并可加载自定义 GGUF。音频与文本默认不出本机，无强制账号。Windows 为主要平台，Linux X11 可用、Wayland 受组合器快捷键限制，暂无 macOS 版本，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 个 ASR 模型目录 + 自定义 GGUF 加载（SHA-256 校验）
- 本地转录、翻译与 llama.cpp 文本编辑，音频不出本机
- 系统音频采集转录与 Silero VAD 长音频分段
- LAN 加密同步（AES-256-GCM）与 CLI/PowerToys Run 命令

## 适用场景

- 在任意应用中按键说话即输出文字，离线听写
- 录制会议或窗口音频并转录成文字
- 离线翻译和 AI 润色听写文本
- 本地化处理语音数据、不上传云端

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L27: **VoiceDeck — an open-source, offline alternative to Wispr Flow for Windows and Linux.** Dictate into any app, tran
> L39: |Local recognition on transcribe.cpp (ggml)|Speech and text stay on your computer by default, no mandatory cloud ac

## 星数曲线

```mermaid
xychart-beta
    title "GooDAnDReaDY/VoiceDeck 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 14
    line [3, 13, 13]
```

2026-12-14 3 → 2026-12-21 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `18b6d2f56401` · [字段定义](../../DATASET.md)*
