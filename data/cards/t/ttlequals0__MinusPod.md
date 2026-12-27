# ttlequals0/MinusPod

⭐ 652 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 服务：播放前用 LLM 检测并切除广告**

自托管媒体服务器：订阅 RSS 播客或 YouTube 频道/播放列表后，先转写音频、由 LLM 标记广告片段并用校验与边界复查确认，再由 FFmpeg 切除，重新生成 RSS 供播客客户端订阅。播客转写可用本地 faster-whisper/Parakeet 或远程 API；广告检测接 Anthropic、OpenRouter、Ollama 或任意 OpenAI 兼容端点。YouTube 路径用 yt-dlp 下载音频并按 SponsorBlock 标记切除，LLM 为可选。无 LLM 也可运行（有限制）；提供 Docker 镜像与 Apple Silicon Mac 应用。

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

- LLM 检测广告并带校验复查与边界复查，不确定切点进入人工审核队列
- 本地转写（faster-whisper/Parakeet）或远程 API（whisper.cpp/Groq/OpenAI/OpenVINO）
- 按播客/网络/全局作用域学习广告模式，并可通过 AdSieve（Beta）共享
- 按 feed 重新生成 RSS、响度均衡、OPML 导入导出与 REST API

## 适用场景

- 在自己服务器上订阅播客，收听前自动去除广告
- 把 YouTube 频道或播放列表转成无广告的播客 feed
- 在多个播客客户端间同步收听进度与待播列表

## 场景标签

 · 领域:播客/媒体工具

## 证据(README 行号)

> L3: MinusPod removes ads from podcasts and YouTube videos on your own server. Add an RSS feed, YouTube channel, playlist
> L5: For podcasts, transcribe locally with faster-whisper or Parakeet, or use a remote API. Choose Claude, Ollama, OpenRo
> L41: - Cut community SponsorBlock marks, with the LLM as an optional addition.

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 582 --> 657
    line [588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630, 640, 641, 645, 647, 648, 650, 651]
```

2026-11-28 588 → 2026-12-27 651（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d83ec40ddf01` · [字段定义](../../DATASET.md)*
