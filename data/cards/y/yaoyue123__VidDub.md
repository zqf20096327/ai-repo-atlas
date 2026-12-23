# yaoyue123/VidDub

⭐ 24 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/yaoyue123/VidDub) · 个人维护 · 中文 README

**给内容创作者：YouTube 视频自动中文配音并发布到国内平台**

VidDub 是一套端到端视频处理管线：通过 yt-dlp 下载 YouTube 视频，本地 Whisper 转写生成带时间戳字幕，经 Google 或 SiliconFlow（Qwen2.5/DeepSeek）翻译为中文，再用 MOSS-TTS-Nano（本地）、Edge-TTS 或 CosyVoice2 合成配音，ffmpeg 替换音轨并生成双语字幕，最后经 social-auto-upload 发布到 Bilibili、抖音、快手、腾讯视频、小红书。提供 Web UI、CLI 与 REST API，Docker Compose 可部署。本地 MOSS+Whisper 路径可离线运行；许可证为 MIT，README 声明仅供个人学习研究使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载→转写→翻译→配音→合成→发布的端到端管线
- 多引擎翻译与配音：Google/SiliconFlow 翻译，MOSS 本地/Edge/CosyVoice2 配音
- 支持声音克隆（CosyVoice2）与 AI 标题/标签生成
- Web UI + CLI + REST API 三种使用方式，Docker Compose 部署

## 适用场景

- 把 YouTube 英文视频自动转成中文配音视频
- 一键把配音后的视频发布到 Bilibili、抖音、快手等平台
- 在无 API Key 条件下用本地 MOSS+Whisper 离线完成配音流程

## 场景标签

`语音合成` `语音识别` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: > **v5.3** 端到端管线：YouTube URL → Whisper STT → 多引擎翻译（Google / SiliconFlow）→ 多引擎 TTS（MOSS 本地 / Edge / CosyVoice2）→ ffm
> L26: 2. 🎙️ **转写** — 使用本地 **Whisper** 将英文语音转为带时间戳的字幕
> L28: 4. 🗣️ **配音** — 使用 **MOSS-TTS-Nano（本地）/ Edge-TTS / CosyVoice2** 合成中文语音

## 星数曲线

```mermaid
xychart-beta
    title "yaoyue123/VidDub 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-23"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-11-24 20 → 2026-12-23 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7541b33c5a22` · [字段定义](../../DATASET.md)*
