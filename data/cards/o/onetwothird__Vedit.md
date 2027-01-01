# onetwothird/Vedit

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/onetwothird/Vedit) · [官网](https://vedit-website-nu.vercel.app/) · 个人维护

**开源 AI 视频剪辑工具：原始素材进，带字幕成片出**

面向内容创作者的自动化视频剪辑工具，以三种形态运行：Windows 桌面应用 Vedit Studio、命令行工具、Claude Code skill。核心机制：转录语音后自动剪除停顿与填充词、从长视频中挑选 20-90 秒高光片段、生成逐词动画字幕，支持约 100 种语言与多平台导出预设。每次剪辑存储为 JSON 格式的编辑决策列表（edl.json），可审查、可版本控制。语音高光需转录功能，游戏高光可离线运行无需 AI key。依赖 Python 3.10+ 与 FFmpeg，NVIDIA GPU 为可选加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动剪除停顿、填充词与废条，并给出挑选理由的高光检测
- 逐词动画字幕与 .srt 导出，覆盖 RTL、CJK、泰文等约 100 种语言
- 编辑以 JSON 编辑决策列表存储，人和 AI 均可修改
- 多格式同源导出（16:9/9:16/1:1/4:5）与人脸感知裁剪

## 适用场景

- 把播客、演讲、直播录像自动剪成 Shorts/TikTok/Reels 短视频
- 为长视频批量生成字幕并修正错词
- 从游戏录像中离线提取精彩瞬间集锦
- 用照片加脚本生成带多角色配音的故事视频

## 场景标签

`图像视频处理` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L30: - **A desktop app, Vedit Studio.** Choose what you are making (nine ways to start), import a long video, pick the b
> L32: - **A Claude Code skill.** Claude reads the word-level transcript, looks at frames from the video, and makes editor
> L43: - **Speech highlights.** Finds the 20 to 90 second moments worth posting in a talk, podcast, webinar or sermon, wit

## 星数曲线

```mermaid
xychart-beta
    title "onetwothird/Vedit 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 23
    line [5, 6, 7, 8, 9, 10, 11, 16, 17, 19, 20, 21, 22, 22]
```

2026-12-03 5 → 2027-01-01 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3813849454c9` · [字段定义](../../DATASET.md)*
