# ttlequals0/MinusPod

⭐ 648 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 服务器：播放前用转录+LLM 剪掉广告**

自托管媒体服务器，指向 RSS 订阅、播放列表或频道后输出去广告后的订阅源。管线为：本地（faster-whisper/Parakeet）或远程 API 转录，LLM 标记广告段并经复核与边界审查，FFmpeg 切割，Flask 重新发布带响度归一化的 RSS。LLM 供应商可自选（Anthropic、OpenRouter、Ollama、System One 或 OpenAI 兼容端点，支持 failover），也可无 LLM 有限运行；YouTube 路径经 yt-dlp 下载并用 SponsorBlock 标记切割。带 Web UI、REST API、模式学习与 AdSieve 分享。声明仅供个人使用。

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

- 转录（faster-whisper/Parakeet/远程 API）+ LLM 标记 + 验证复核的广告切割管线
- 支持 Anthropic、OpenRouter、Ollama、System One 及任意 OpenAI 兼容端点并带 failover
- 五种按源处理模式，不确定切割进入人工审核队列，纠正沉淀为复用模式
- 提供 Docker CPU/GPU 镜像与 Apple silicon Mac 免 Docker 应用

## 适用场景

- 把播客 RSS 源转成无广告订阅源后在播客 App 收听
- 将 YouTube 频道/播放列表转为按 SponsorBlock 标记切割的播客源
- 在家庭服务器上自托管管理订阅、模式与统计

## 场景标签

 · 领域:媒体/自托管服务

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L48: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m
> L67: Plan on an LLM provider: an Anthropic or OpenRouter key, Ollama, System One or any OpenAI-compatible endpoint. See 

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 545 --> 657
    line [554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630, 640, 641, 645, 647, 648]
```

2026-11-25 554 → 2026-12-24 648（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `be6f7b833608` · [字段定义](../../DATASET.md)*
