# kleZ799/clipmint

⭐ 86 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/kleZ799/clipmint) · [官网](https://clipmint.dev) · 个人维护

**本地运行的开源 AI 长视频切 Shorts 工具，面向内容创作者**

桌面应用，将播客、访谈、vlog、教程、游戏直播 VOD 等长视频自动转为 9:16 的 Shorts/Reels/TikTok：识别视频类型、按对应规则为片段打分排序（最高单次 100 条）、切竖屏、烧录逐词字幕、删除停顿、生成标题描述标签，并可发布或定时发布到 YouTube。转录用本地 faster-whisper，仅转录文本发往排名用 AI；内置多提供商回退链，也可全本地用 Ollama。提供 Windows/macOS/Linux 预构建包，无需安装 Python/ffmpeg；Mac 与 Linux 构建未经作者实测。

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

- 本地 faster-whisper 转录，视频不上传，仅排名用文本外发
- 七级 AI 提供商回退链，按配额耗尽自动切换
- 摄像头画面叠于游戏画面之上的人脸跟随 9:16 裁切
- 按视频类型（直播/vlog/播客/教程/体育）分别排序并给出评分理由

## 适用场景

- 把游戏直播录像当天切成带字幕的 Shorts
- 批量把播客切成排好序的短视频并定时发布到 YouTube
- 不想订阅付费剪辑服务、在自己电脑上离线生成短视频

## 场景标签

`图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: A free, open-source AI clip generator for podcasts, interviews, vlogs,
> L210: Transcribes the audio locally with faster-whisper, then ranks every moment for
> L151: **Gemini → Groq → OpenRouter → Ollama → Custom → OpenAI → Claude**, free before paid, switching on a spent quota *

## 星数曲线

```mermaid
xychart-beta
    title "kleZ799/clipmint 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 47 --> 87
    line [50, 53, 57, 60, 65, 66, 71, 73, 74, 75, 76, 79, 80, 82, 83, 82, 84, 84]
```

2026-11-18 50 → 2026-12-17 84（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `de2bc8e9afc0` · [字段定义](../../DATASET.md)*
