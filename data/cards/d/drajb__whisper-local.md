# drajb/whisper-local

⭐ 218 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/drajb/whisper-local) · [官网](https://gekro.com) · 个人维护

**为 Windows/macOS 用户提供完全离线的本地语音听写工具**

基于 faster-whisper（CTranslate2）构建的开源 AI 听写工具，按住快捷键说话，文字直接出现在光标处，运行于本地不联网。功能包括全局按住说话热键、语音命令、文本改写转换、多语言自动检测、录音文件转录（输出文本/Markdown/SRT/VTT）、GPU 加速（NVIDIA/AMD/Intel）与 CPU 运行。首次启动需下载 141 MB 模型，之后完全离线。提供 Windows 安装包，macOS 与两种平台均可通过 pipx 安装。MIT 许可，个人开发者维护的社区工具，无支持 SLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住说话热键 + 预录缓冲，任意应用中光标处输出文字
- 完全本地运行，无网络调用，无账号/API key/遥测
- 本地 Ollama 改写文本与可选 LLM 清理（默认关闭）
- 录音文件离线转录为文本/Markdown/SRT/VTT 字幕

## 适用场景

- 不想把语音上传云端时在任何应用里进行语音输入
- 离线转录会议、访谈和语音备忘录
- 用语音命令触发快捷键或运行 shell 命令
- 隐私敏感场景下的无障碍语音打字

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: ### Free, Open-Source, **100% Offline** AI Dictation for Windows & macOS
> L33: Whisper Local is a **free, open-source, fully offline alternative to Wispr Flow, Dragon, and Otter** for power user
> L76: - 🎧 **Transcribe recordings** — meetings, interviews and voice memos (mp3, m4a, wav, mp4, mov and more) to text, Ma

## 星数曲线

```mermaid
xychart-beta
    title "drajb/whisper-local 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 187 --> 220
    line [189, 190, 193, 195, 196, 197, 199, 202, 204, 206, 207, 209, 208, 210, 211, 212, 213, 215, 216, 217, 218, 218]
```

2026-11-17 189 → 2026-12-16 218（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `42fa95fae942` · [字段定义](../../DATASET.md)*
