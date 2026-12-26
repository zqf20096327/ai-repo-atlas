# vivekpanchal/Clipper

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vivekpanchal/Clipper) · 个人维护

**本地运行的 AI 视频剪辑工具：长视频生成竖屏短视频**

在本地 PC 运行的开源 AI 视频剪辑工具：将长视频或播客转为 YouTube Shorts/TikTok/Reels 竖屏剪辑。流程为 faster-whisper 逐词转写、语言模型挑选并按 hook 等五维评分排序片段、FFmpeg 渲染 1080x1920 带逐词动画字幕的视频。默认使用本地模型（Ollama），可选 LM Studio/OpenRouter/OpenAI 等 OpenAI 兼容后端；发布经 Postiz 中转。仅支持 Windows，支持 NVIDIA GPU 加速渲染（NVENC），无面部分析，音频文件不支持。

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

- faster-whisper 转写 + 语言模型挑选与五维评分排序片段
- 三种逐词动画字幕样式，自动检测语言
- NVENC 硬件渲染，各阶段缓存支持断点重试
- 通过 Postiz 发布/定时发布到 YouTube、TikTok、Instagram、Facebook

## 适用场景

- 把播客节目切成多条竖屏短视频
- 为 YouTube 演讲视频生成带字幕的 Shorts 片段
- 本地处理视频避免素材上传云端
- 剪辑后定时发布到多个社交平台

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Turn a long video or podcast into vertical clips for YouTube Shorts, TikTok and Instagram Reels.
> L6: Clipper finds the best moments, adds word-by-word captions, and writes the title, description and hashtags.
> L85:   -> transcribe   faster-whisper, with a time for every word
> L86:   -> pick clips   a language model proposes, scores and ranks moments

## 星数曲线

```mermaid
xychart-beta
    title "vivekpanchal/Clipper 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d017ba11d623` · [字段定义](../../DATASET.md)*
