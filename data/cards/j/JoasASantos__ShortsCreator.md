# JoasASantos/ShortsCreator

⭐ 11 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/JoasASantos/ShortsCreator) · 个人维护 · 中文 README

**为创作者把链接/主题/长视频转成竖屏短视频并自动发布**

读取主题、文章链接、视频、图片或 GitHub 仓库，生成脚本、配音、卡拉OK字幕，渲染 1080×1920 MP4，并对最终文件做格式审计（分辨率、黑边、LUFS、字幕位置），失败时自动修正重渲染。支持 YouTube Shorts/TikTok/Instagram Reels/LinkedIn 的 API 发布与排期，并把播放数据回灌到脚本提示词。需 Python 3.11+、Node 20+、FFmpeg，通过 make setup 安装。语音默认 edge-tts，可选 ElevenLabs/fish.audio/XTTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持从主题/文章/视频/图片/仓库生成竖屏短视频
- 对最终渲染文件做 QA 审计并自动修正重渲染
- 通过平台 API 发布与排期，播放数据回灌脚本
- 模型回退链与每段调用的记录

## 适用场景

- 把长视频批量切成多条短视频并按日排期发布
- 从文章或仓库生成带旁白的解说短视频
- 多平台（YouTube/TikTok/Instagram/LinkedIn）一键分发

## 场景标签

`视频生成` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Turns a link, a topic, a repository, photos or a long video into 9:16 vertical
> L110: Requires **Python 3.11+**, **Node 20+** and **FFmpeg**. One command per

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/ShortsCreator 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-12-09", "2026-12-26", "2026-12-31"]
    y-axis "stars" 4 --> 12
    line [5, 10, 11, 11]
```

2026-10-18 5 → 2026-12-31 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f8448c60f45b` · [字段定义](../../DATASET.md)*
