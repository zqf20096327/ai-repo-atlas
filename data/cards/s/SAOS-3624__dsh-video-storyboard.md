# SAOS-3624/dsh-video-storyboard

⭐ 676 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/SAOS-3624/dsh-video-storyboard) · [官网](https://github.com/SAOS-3624/dsh-video-storyboard) · 个人维护 · 中文 README

**给 DeepSeek Harness 用的视频分镜插件：把视频压成一张可读宫格图**

DeepSeek Harness（DSH）的视频理解插件，提供 video_storyboard、video_zoom、video_probe、video_locate、video_subtitles、video_index、video_danmaku 七个工具。核心机制是按切点把视频切段，一段一帧，格子大小按切点密度分八档，DP 按行打包成宫格图（一张约 222-994 token），配一份带时间码与台词的文本清单。依赖 ffmpeg/ffprobe，yt-dlp 与 ASR 为可选；不托管不分发视频内容，缓存本地自动淘汰。v0.5.0 起采用 Apache-2.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一格 = 一个镜头，格子大小编码切点密度（八档）
- 七个工具：分镜、局部放大、时间码定位、硬字幕提取、B 站索引与弹幕
- auto 档位按时长定张数预算并挑最省档
- 支持本地字幕轨、transcriptFile 与本机 ASR（sherpa/funasr/云端）三级转写

## 适用场景

- 让 agent 回答'第几分钟发生了什么'这类视频时间定位问题
- 长视频低成本摘要：一条 PV 压成一张图
- 为无字幕轨的视频（PV/唱歌画面）提取硬字幕
- 分析 B 站视频的弹幕讨论内容

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: > 让 AI 真正"看过"一段视频：**一张分镜图 + 一份带时间码的文本清单**，模型据此回答"第 3 分钟发生了什么""这句话对应哪一格"。
> L44: ## 七个工具
> L171: dsh plugin --profile web add dsh-video-storyboard       # 装插件，然后重启 DSH

## 星数曲线

```mermaid
xychart-beta
    title "SAOS-3624/dsh-video-storyboard 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 607 --> 682
    line [613, 619, 623, 625, 626, 628, 630, 632, 638, 643, 645, 646, 651, 652, 656, 658, 659, 664, 667, 668, 669, 676]
```

2026-12-01 613 → 2026-12-31 676（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `530392d04ee4` · [字段定义](../../DATASET.md)*
