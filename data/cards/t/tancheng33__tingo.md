# tancheng33/tingo

⭐ 57 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**本地录音转写的 AI 会议纪要桌面应用，录音不上传**

Tingo 录制 Zoom/Teams/腾讯会议/飞书等通话与麦克风音频，在本地完成转写与说话人分离，再由用户选择的 LLM 生成结构化纪要：主题、决议、带负责人和期限的待办、风险与鱼骨图。每条结论绑定时间戳可回听原声，无证据的鱼骨分支被标红。提供 Windows/macOS 安装包（约 13 MB，语音模型首次启动另行下载）和基于 FunASR 的命令行版本。离线生成纪要需通过 Ollama 加载本地模型。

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

- 本地转写与说话人分离，音频不上传；Ollama 可实现全离线纪要
- 纪要逐条绑定录音时间戳，鱼骨图分支引用原话并标记无证据结论
- 支持 X-ASR/SenseVoice/Paraformer/Parakeet 等可切换语音模型，中英混说
- 导出 PDF/Word/SRT/Obsidian/Excalidraw，支持飞书/钉钉/企微群机器人

## 适用场景

- 给远程会议自动生成带时间戳出处的纪要和待办
- 录音涉密、要求音频不出本机的团队做会议记录
- 把会议纪要自动归档到 Obsidian 或分享到群机器人
- 检查会议结论哪些有原话依据、哪些凭空断言

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L23: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L27: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L31: - **The desktop installer is about 13 MB.** Tingo downloads speech models separately at first launch. The app runs 

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 47 --> 58
    line [48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-11-22 48 → 2026-12-21 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e6c32f22239c` · [字段定义](../../DATASET.md)*
