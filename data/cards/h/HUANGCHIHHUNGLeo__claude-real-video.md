# HUANGCHIHHUNGLeo/claude-real-video

⭐ 2,495 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) · [官网](https://leoaido.com/crv-pro/) · 个人维护 · 中文 README

**让 AI agent 本地读取视频：关键帧+时间戳逐字稿**

CRV 是供 AI agent 观看视频的工具：对 URL（YouTube/Reels/TikTok，经 yt-dlp）或本地文件做场景感知关键帧提取、滑动窗口去重，并用本地 Whisper 生成带时间戳的逐字稿；agent 可通过 read_video/listen_audio 回读任意时间段的帧与音频。提供 CLI（crv）、MCP server、本地网页界面（crv-web）与 agent skill 安装。处理全部在本机运行，视频不上传；转录需 ffmpeg，[whisper] 额外提供语音转文字。MIT 许可，无需 API key。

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

- 场景感知关键帧提取 + 滑动窗口去重，固定 1fps 采样 58 帧可压缩至 26 帧
- 本地 Whisper 时间戳逐字稿，[fast] 额外切换 faster-whisper + Silero VAD，[mlx] 支持 Apple Silicon GPU 转录
- 支持 --from/--to 时间窗分析、--crop 区域裁剪、--speakers 多说话人标注
- 可通过 npx skills add 安装到 Claude Code、Cursor、Codex、Copilot、Gemini CLI 等 50+ agent 宿主

## 适用场景

- 把 YouTube 视频链接贴进 agent，让它总结或回答视频内容
- 从长会议录像截取时间窗并回读细节片段
- 将讲座/演示视频转为关键帧+逐字稿供 LLM 阅读
- 作为通用视频关键帧提取器（无 ML 模型下载）

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: **CRV: the video intelligence engine for AI agents**
> L31: |See the video|Scene-aware keyframes, near-duplicates dropped, every frame timestamped|
> L32: |Know what was said|A timestamped transcript from Whisper, run locally|

## 星数曲线

```mermaid
xychart-beta
    title "HUANGCHIHHUNGLeo/claude-real-video 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2348 --> 2508
    line [2361, 2362, 2363, 2367, 2371, 2372, 2376, 2380, 2415, 2424, 2426, 2429, 2430, 2438, 2440, 2446, 2449, 2451, 2455, 2459, 2463, 2465, 2468, 2474, 2484, 2489, 2495]
```

2026-12-01 2,361 → 2026-12-30 2,495（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `86e17418e096` · [字段定义](../../DATASET.md)*
