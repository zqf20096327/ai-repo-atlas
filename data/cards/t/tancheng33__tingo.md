# tancheng33/tingo

⭐ 51 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**给 Mac 用户的本地会议纪要应用：录音不上传、逐句可溯源**

Tingo 是一款本地优先的 macOS 会议纪要应用：录制 Zoom/Teams/Google Meet/腾讯会议/飞书等系统音频与麦克风，在设备端完成转写与说话人分离（SenseVoice、Paraformer、Fun-ASR-Nano、Apple Speech 可切换），再由用户配置的 LLM 生成结构化纪要（议题、决定、行动项、风险、鱼骨图），每条结论带时间戳可回跳原话。音频全程不离开本机；纪要生成时转写文本发送至所配置的 LLM 端点（本地 Ollama 则全程离线）。桌面版约 13 MB（Tauri+Rust），另提供基于 Python/FunASR 的命令行版。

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

- 设备端多语言转写与说话人分离，音频不上传
- 纪要逐行绑定时间戳，鱼骨图分支标注无证据项
- 每 2 分钟滚动生成 Live minutes，会中实时纪要
- 导出 PDF/Word/SRT/Obsidian 及飞书、钉钉、企业微信群机器人分享

## 适用场景

- 不想让会议录音上传云端的本地会议记录
- 中文会议需要标点、数字、人名识别更好的转写
- 事后核对纪要结论在录音里的原始出处
- 把会议纪要归档进 Obsidian 或分享到群聊机器人

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L17: - **Audio never leaves your Mac.** Speech recognition and speaker diarization run locally; nothing is uploaded. Min

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-02"]
    y-axis "stars" 42 --> 52
    line [43, 44, 45, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-08 43 → 2026-12-02 51（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `acb8b63f54b5` · [字段定义](../../DATASET.md)*
