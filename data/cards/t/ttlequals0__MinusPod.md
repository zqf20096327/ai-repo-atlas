# ttlequals0/MinusPod

⭐ 651 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 广告自动移除服务器**

自托管服务：添加 RSS、YouTube 频道/播放列表/视频后，转写音频并由 LLM 检测广告片段，经验证与边界复查后由 FFmpeg 剪切，重新生成 RSS 供播客应用订阅。本地转写用 faster-whisper 或 Parakeet，也可用远程 API；广告检测支持 Anthropic、OpenRouter、Ollama 或任意 OpenAI 兼容端点，可配置 failover。提供 Docker 镜像（CPU/GPU）与 Apple silicon Mac 应用，含 Web UI、REST API、模式学习与 AdSieve 模式分享（Beta）。仅限个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测广告 + 验证复查与边界复核流水线，不确定剪切进入人工审核队列
- 本地转写支持 faster-whisper/Parakeet，远程支持 whisper.cpp/Groq/OpenAI/OpenVINO
- LLM 提供方可配置 failover，支持任意 OpenAI 兼容端点
- 按播客/网络/全局作用域学习广告模式，可通过 AdSieve 分享

## 适用场景

- 自建服务器上自动剪掉播客节目中的广告
- 把 YouTube 频道或播放列表转成去广告的播客订阅源
- 用播客 App 订阅经处理的 RSS 源收听

## 场景标签

 · 领域:媒体处理/播客工具

## 证据(README 行号)

> L3: MinusPod removes ads from podcasts and YouTube videos on your own server. Add an RSS feed, YouTube channel, playlist
> L5: For podcasts, transcribe locally with faster-whisper or Parakeet, or use a remote API. Choose Claude, Ollama, OpenRo
> L50: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1ae173b57d0d` · [字段定义](../../DATASET.md)*
