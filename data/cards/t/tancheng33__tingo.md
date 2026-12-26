# tancheng33/tingo

⭐ 65 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**本地录音转写的开源 AI 会议纪要桌面应用**

Tingo 是面向 Windows 与 macOS 的开源会议纪要应用：录制 Zoom、Teams、腾讯会议、飞书等通话与麦克风音频，在本机完成转写与说话人分离，再由用户选择的 LLM 生成含议题、决定、待办与风险的结构化纪要。每条纪要带时间戳可回听原话，支持证据引用的鱼骨图、实时草稿、跨会议搜索、说话人自动命名与语音记忆。桌面安装包约 13 MB，语音模型首次启动单独下载（约 644 MB）；另有基于 Python 与 FunASR 的命令行版本。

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

- 本地转写与说话人分离，音频不上传；可配 Ollama 离线生成纪要
- 每条纪要带时间戳回放，鱼骨图分支绑定原始引文并标记无证据结论
- 支持 X-ASR、SenseVoice、Paraformer、Parakeet 等可切换语音识别模型
- 导出 PDF、Word、SRT、Obsidian 及飞书/钉钉/企微群机器人

## 适用场景

- 给线上会议生成带出处可回听的结构化纪要与待办
- 不希望录音上传云端、需要本地离线处理
- 中英混说会议的转写与纪要整理
- 把会议纪要自动归档到 Obsidian 或分享到群机器人

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L23: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L27: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L153: The command-line version is built on Python (FunASR) and suits scripts and batch processing. It needs Python 3.11+

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 49 --> 66
    line [50, 51, 52, 53, 54, 55, 56, 57, 62, 65, 65]
```

2026-11-27 50 → 2026-12-26 65（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4493404f823e` · [字段定义](../../DATASET.md)*
