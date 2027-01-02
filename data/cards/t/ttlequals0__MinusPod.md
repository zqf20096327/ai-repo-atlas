# ttlequals0/MinusPod

⭐ 663 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 去广告服务器：播放前剪除广告**

自托管服务器，用户添加 RSS、YouTube 频道、播放列表或视频后，在自家播客客户端订阅经处理的源。播客流程：本地（faster-whisper/Parakeet）或远程 API 转写，由 LLM 标记广告段，经复核与边界审查后由 FFmpeg 剪切，Flask 提供修改后的源；YouTube 路径用 yt-dlp 下载音频并按 SponsorBlock 标记去广告。支持五种处理模式、人工复核队列、学习型广告模式与 AdSieve 模式共享，无 LLM 也可在功能受限下运行。提供 Docker 镜像与 Apple Silicon Mac 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测转写中的广告段，附复核与边界审查两道校验
- 本地转写支持 faster-whisper 与 Parakeet，另支持 whisper.cpp/Groq/OpenAI/OpenVINO 远程方式
- 模式学习按播客/网络/全局分级，支持 AdSieve 共享（Beta）
- YouTube 频道转播客源，基于 SponsorBlock 标记剪切

## 适用场景

- 在自家服务器上为播客订阅源自动剪除广告
- 把 YouTube 频道或播放列表转成去广告的播客源
- 不确定的剪切进入复核队列，用人工修正积累广告模式

## 场景标签

 · 领域:媒体/内容处理工具

## 证据(README 行号)

> L3: MinusPod removes ads from podcasts and YouTube videos on your own server. Add an RSS feed, YouTube channel, playlist
> L5: For podcasts, transcribe locally with faster-whisper or Parakeet, or use a remote API. Choose Claude, Ollama, OpenRo
> L52: The transcriber turns the episode into text. An LLM marks the ad segments. FFmpeg cuts them, and Flask serves the m
> L71: Plan for an LLM provider: an Anthropic or OpenRouter key, Ollama, System One, or any OpenAI-compatible endpoint. Se

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 596 --> 669
    line [602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630, 640, 641, 645, 647, 648, 650, 651, 652, 658, 662, 663, 663]
```

2026-12-04 602 → 2027-01-02 663（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7a8474756ce1` · [字段定义](../../DATASET.md)*
