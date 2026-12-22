# ttlequals0/MinusPod

⭐ 645 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 广告切除服务器：播放前自动剪掉广告**

自托管服务器，订阅 RSS 播客源或 YouTube 播放列表/频道，在用户播放前移除广告：本地（faster-whisper/Parakeet）或远程 API 转写文本，LLM 标记广告段落并经校验与边界复核，FFmpeg 执行切割，Flask 重新生成并托管修改后的订阅源。YouTube 侧依靠 yt-dlp 下载与 SponsorBlock 标记。支持 BYO LLM（含 OpenAI 兼容端点与故障转移）、五种处理模式、人工复核队列、模式学习与 AdSieve 分享，提供 Web UI、REST API、密码认证与备份。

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

- LLM 检测转写中的广告，配合校验、边界复核与音频线索等多重依据
- 本地转写支持 faster-whisper/Parakeet，远程支持 whisper.cpp/Groq/OpenAI/OpenVINO
- LLM 提供方可接入 Anthropic/OpenRouter/Ollama/System One 或任意 OpenAI 兼容端点并支持故障转移
- 按播客/网络/全局的作用域模式学习，复核队列中的人工修正转化为模式

## 适用场景

- 订阅播客 RSS，自动生成去除广告后的本地订阅源
- 把 YouTube 播放列表或频道转成无广告的播客订阅
- 通过 AdSieve 共享与复用广告模式
- 用 REST API 与 webhook 将广告处理纳入自动化流程

## 场景标签

 · 领域:媒体/播客工具

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, and a verification pass and boundary reviewer check each cut. How it works
> L48: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 545 --> 654
    line [554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630, 640, 641, 645]
```

2026-11-23 554 → 2026-12-22 645（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `45c81f60dda9` · [字段定义](../../DATASET.md)*
