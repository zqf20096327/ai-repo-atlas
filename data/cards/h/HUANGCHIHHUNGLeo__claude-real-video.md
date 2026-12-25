# HUANGCHIHHUNGLeo/claude-real-video

⭐ 2,468 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) · [官网](https://leoaido.com/crv-pro/) · 个人维护 · 中文 README

**让 AI agent 真正读取视频内容：关键帧+逐字稿本地提取工具**

面向 agent 与 LLM 的视频输入层：输入 YouTube/Reels/TikTok 链接或本地文件，用 ffmpeg 做场景感知关键帧抽取并去重，本地运行 Whisper 生成带时间戳的逐字稿，agent 可用 read/listen 回看任意片段并支持裁剪、说话人标注（diarization）。提供 CLI、Web 页面、MCP server 与 agent skill 安装方式；处理全程在本机进行，视频不上传；无 API key 要求。限制：ffmpeg 为必需系统依赖，无 [whisper] extra 则无语音转写。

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

- 场景感知关键帧抽取+滑动窗口去重（对比固定 1fps 采样减少帧数）
- 本地 Whisper/faster-whisper/mlx-whisper 三级转写，含 Silero VAD 防幻听门控
- read/listen 支持任意时间段回看、裁剪与音频提取
- 支持 skill 安装至 Claude Code、Cursor、Codex、Copilot、Gemini CLI 等宿主

## 适用场景

- 把视频链接贴给 agent，让它回答关于视频的问题
- 长会议录像只分析指定时间窗（--from/--to）
- 作为通用视频关键帧提取器使用（无需下载 ML 模型）
- 观看带多说话人的访谈/播客并生成说话人标注逐字稿

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Let your AI agent watch a video: see the frames, read what was said, rewind to any moment, hear the audio. Free, ope
> L59: CRV gives an agent a first look at a video, then lets it rewind to verify a
> L103: Not doing LLM work? It also works as a **general-purpose video keyframe extractor** —

## 星数曲线

```mermaid
xychart-beta
    title "HUANGCHIHHUNGLeo/claude-real-video 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2332 --> 2480
    line [2344, 2346, 2351, 2355, 2361, 2362, 2363, 2367, 2371, 2372, 2376, 2380, 2415, 2424, 2426, 2429, 2430, 2438, 2440, 2446, 2449, 2451, 2455, 2459, 2463, 2465, 2468]
```

2026-11-26 2,344 → 2026-12-25 2,468（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e92a256438c` · [字段定义](../../DATASET.md)*
