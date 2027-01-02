# HUANGCHIHHUNGLeo/claude-real-video

⭐ 2,505 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) · [官网](https://leoaido.com/crv-pro/) · 个人维护 · 中文 README

**让 AI agent 观看视频的工具：关键帧+逐字稿，本地处理**

CRV 为 agent 提供视频理解输入：按场景变化提取关键帧、去除近似重复帧、生成带时间戳的 Whisper 逐字稿，并支持回读任意时间段的帧与音频（read/listen 命令）。输入支持 YouTube/Reels/TikTok 链接（yt-dlp）或本地文件，全部在本机处理。提供 CLI（crv）、本地 Web 界面（crv-web）、MCP server，以及一条命令安装到 Claude Code、Cursor、Codex、Copilot、Gemini CLI 等 agent 宿主的 skill。非 LLM 用途下也可作为通用关键帧提取器（无需下载模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景感知关键帧提取+滑窗去重，帧均带时间戳
- Whisper 本地转录，支持 faster-whisper 与 Apple Silicon GPU（mlx-whisper）加速
- read/listen 可回读任意时间段的帧与原音频，支持裁剪与窗口分析
- 一条命令安装为 skill，兼容 50+ agent 宿主；MIT 许可、无需 API key

## 适用场景

- 让 Claude 等 agent 分析一段视频链接或本地视频
- 长会议录像只分析指定时间段并生成逐字稿
- 把视频关键帧与字幕整理进自己的笔记库
- 仅作通用视频关键帧提取（不跑 ML 模型）

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: Let your AI agent watch a video: see the frames, read what was said, rewind to any moment, hear the audio. Free, ope
> L59: CRV gives an agent a first look at a video, then lets it rewind to verify a
> L106: **Using Claude Code — or any coding agent?** One command installs the skill

## 星数曲线

```mermaid
xychart-beta
    title "HUANGCHIHHUNGLeo/claude-real-video 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2354 --> 2516
    line [2367, 2371, 2372, 2376, 2380, 2415, 2424, 2426, 2429, 2430, 2438, 2440, 2446, 2449, 2451, 2455, 2459, 2463, 2465, 2468, 2474, 2484, 2489, 2495, 2498, 2503, 2503]
```

2026-12-04 2,367 → 2027-01-02 2,503（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6484a2544184` · [字段定义](../../DATASET.md)*
