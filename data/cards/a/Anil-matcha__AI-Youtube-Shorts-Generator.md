# Anil-matcha/AI-Youtube-Shorts-Generator

⭐ 6,872 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [官网](https://www.vadoo.tv/ai-youtube-shorts-generator) · 个人维护

**开源 AI 短视频切片工具：长 YouTube 视频自动生成竖屏 shorts**

将长篇 YouTube 视频转为 9:16 竖屏短视频的 Python CLI 与库：下载视频→Whisper 转录→LLM 按病毒式传播框架（钩子、情绪峰值、冲突等）对片段评分排序→去重→自动竖屏裁剪。提供两种模式：默认 API 模式经 MuAPI 完成；本地模式用 yt-dlp、faster-whisper、ffmpeg/OpenCV 在本机运行，仅 LLM 调用远程。MIT 许可，支持批量处理、JSON 输出与白标嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 高光检测：按病毒式传播框架输出评分、钩子句与理由
- 双模式：MuAPI API 模式或本地模式（yt-dlp + faster-whisper + ffmpeg/OpenCV）
- 长视频自动分块与重叠高光去重
- CLI + Python 库 + JSON 输出，支持任意宽高比

## 适用场景

- 把播客/访谈长视频批量切成短视频发布到 TikTok/Reels
- 自建剪辑流水线，导入 generate_shorts() 库函数
- 无水印、无按条计费地处理自有视频内容

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **The open-source alternative to Opus Clip, Vidyo.ai, Klap, SubMagic, 2short.ai, and other AI clipping tools.** Drop
> L40: - **🔀 Two Modes — API (fast) or Local (offline)**: Default `--mode api` uses MuAPI for download/transcription/cropp

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/AI-Youtube-Shorts-Generator 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6537 --> 6902
    line [6567, 6584, 6604, 6613, 6634, 6652, 6680, 6697, 6708, 6717, 6728, 6739, 6758, 6776, 6779, 6785, 6795, 6806, 6811, 6821, 6826, 6831, 6842, 6854, 6861, 6864, 6872]
```

2026-11-26 6,567 → 2026-12-25 6,872（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a0b7f0993dfb` · [字段定义](../../DATASET.md)*
