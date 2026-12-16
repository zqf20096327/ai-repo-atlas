# HUANGCHIHHUNGLeo/claude-real-video

⭐ 2,440 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) · [官网](https://leoaido.com/crv-pro/) · 个人维护 · 中文 README

**让 LLM 读取视频的 CLI：场景感知关键帧+转录**

crv 是一个本地运行的 Python CLI/Skill：输入 YouTube/Reels/TikTok 链接或本地视频文件，按画面变化提取关键帧、去除近似重复帧，并用 Whisper 转录音频，输出帧图、带时间戳的转录与 MANIFEST，供粘贴给任意 LLM 阅读。全部处理在本机完成，视频不上传，工具本身无需 API key。可通过 pip 安装，或以 skill 形式安装进 Claude Code、Codex 等 agent 宿主；另有付费版 crv Pro 提供运镜分析、屏幕文字识别等附加内容。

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

- 场景变化检测+滑窗去重，替代固定间隔采样以减少 token
- URL（yt-dlp）或本地文件输入，Whisper 转录含语言检测与说话人标注
- 本地 Web 界面 crv-web 与 --viewer 结果查看器，无需终端
- 支持 --from/--to 时间窗、--why 主题聚焦、--kb 笔记保存

## 适用场景

- 把视频链接粘贴给 Claude/ChatGPT 前先提取关键帧与转录
- 处理讲座录屏、会议视频，只分析关注的时间段
- 作为通用视频关键帧提取器（无需 ML 模型）

## 场景标签

 · 领域:LLM 工具/多模态预处理

## 证据(README 行号)

> L50: `claude-real-video` does it differently, and **the processing runs locally**: point it at a URL or a
> L53: you a clean folder any LLM can read. All the processing happens on your own machine — what gets sent anywhere is on
> L79: **Using Claude Code — or any coding agent?** One command installs the skill
> L120: 安裝：`pip install "claude-real-video[whisper]"`，需要先裝好 ffmpeg。完整中文介紹：https://leoaido.com/crv-pro/zh/

## 星数曲线

```mermaid
xychart-beta
    title "HUANGCHIHHUNGLeo/claude-real-video 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2310 --> 2449
    line [2321, 2323, 2326, 2325, 2328, 2330, 2333, 2339, 2344, 2346, 2351, 2355, 2361, 2362, 2363, 2367, 2371, 2372, 2376, 2380, 2415, 2424, 2426, 2429, 2430, 2438]
```

2026-11-17 2,321 → 2026-12-16 2,438（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `30a4262d110f` · [字段定义](../../DATASET.md)*
