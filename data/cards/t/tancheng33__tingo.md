# tancheng33/tingo

⭐ 62 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**本地录音转写+离线生成会议纪要的桌面应用**

面向 Windows/macOS 的开源桌面会议纪要应用：录制 Zoom/Teams/腾讯会议/飞书等通话音频，在本机完成转写与说话人区分，由所选 LLM 生成带主题、决策、待办与风险的纪要，每条结论附时间戳可回跳原录音，并生成引用原文的鱼骨图。转写默认本地进行（X-ASR zh-en），纪要生成可用 Ollama 离线完成。安装包约 13 MB，语音模型首次启动单独下载（约 644 MB）。另提供基于 Python/FunASR 的命令行版本，需 Python 3.11+ 与 ffmpeg。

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

- 本地转写与说话人识别，支持 Ollama 离线生成纪要
- 纪要每行带时间戳回跳录音，鱼骨图分支绑定原文引用并标记无证据分支
- 可更换 6 种语音识别模型（X-ASR/SenseVoice/Paraformer/Parakeet 等）
- 导出 PDF/Word/SRT/Obsidian，可推送飞书/钉钉/企微群机器人

## 适用场景

- 不录音上云的前提下给会议生成结构化纪要与待办
- 中英混合会议的本地转写与说话人区分
- 把会议结论回溯到原话录音进行核对
- 将纪要导出 Obsidian 或分享到群机器人

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L23: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L27: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L153: The command-line version is built on Python (FunASR) and suits scripts and batch processing. It needs Python 3.11+

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 48 --> 63
    line [49, 50, 51, 52, 53, 54, 55, 56, 57, 62]
```

2026-11-25 49 → 2026-12-24 62（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a9d985345f2c` · [字段定义](../../DATASET.md)*
