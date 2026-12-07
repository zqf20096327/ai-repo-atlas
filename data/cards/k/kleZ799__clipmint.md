# kleZ799/clipmint

⭐ 80 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kleZ799/clipmint) · [官网](https://clipmint.dev) · 个人维护

**本地运行的 AI 短视频切片工具：长视频自动生成带字幕 Shorts**

桌面应用将长视频（播客、访谈、vlog、教程、游戏直播 VOD）自动切片为 9:16 的 Shorts/Reels/TikTok：先用本地 faster-whisper 转录，再按视频类型选取规则排序精彩片段，裁切画面、烧录逐词字幕、剪除停顿，并生成标题、描述与标签。切片排序通过 LLM API 完成，带多提供商回退链，转录始终在本地进行。提供 Windows/Mac/Linux 安装包，浏览器界面，无订阅、无水印。Mac 与 Linux 构建未在真实设备上测试。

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

- 本地 faster-whisper 转录，仅转录文本发送给排序 AI
- 六家 LLM 回退链（Gemini→Groq→OpenRouter→Ollama→OpenAI→Claude）
- 网络摄像头叠加游戏画面裁切与逐词字幕（四种样式）
- 直接上传 YouTube 并支持定时发布，多频道配置

## 适用场景

- 把游戏直播 VOD 自动剪成带字幕的 Shorts
- 播客/访谈自动提取精彩片段并生成标题标签
- 完全离线用本地 Ollama 模型完成切片排序
- 一周的 Shorts 一键定时排期发布

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: A free, open-source AI clip generator for podcasts, interviews, vlogs,
> L16: uploaded unless you press Upload — transcription runs on your PC, and only the
> L151: **Gemini → Groq → OpenRouter → Ollama → OpenAI → Claude**, free before paid, switching on a spent quota *or* on

## 星数曲线

```mermaid
xychart-beta
    title "kleZ799/clipmint 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 13 --> 86
    line [19, 34, 36, 38, 39, 40, 41, 42, 46, 50, 53, 57, 60, 65, 66, 71, 73, 74, 75, 76, 79, 80, 80]
```

2026-11-07 19 → 2026-12-07 80（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ee6cc00d69f2` · [字段定义](../../DATASET.md)*
