# ttlequals0/MinusPod

⭐ 620 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客/YouTube 服务器：播放前移除广告**

自托管服务器，订阅 RSS 播客、YouTube 播放列表或频道后，在播放前完成广告检测与剪辑。流程：本地（faster-whisper/NVIDIA Parakeet）或远程转录后，由 LLM 标记广告段并由第二道校验与可选复核确认边界，FFmpeg 执行剪辑，Flask 重新发布改后的 RSS feed。用户修正沉淀为跨集 pattern，重复广告无需再调 LLM。LLM 可选，设 provider=none 时仅用音频线索、指纹、文本差异与 SponsorBlock。部署依赖 Docker（amd64/arm64），GPU 非必需；仅限个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测+二道校验+可选复核的广告边界判定，支持逐集类别（sponsor/自推广/片头尾）与逐 feed 动作
- 转录后端可选 faster-whisper、NVIDIA Parakeet、whisper.cpp、Groq、OpenAI、OpenVINO
- 无 LLM 模式：仅凭音频线索、指纹、cross-fetch 差异与 SponsorBlock 运行
- 低置信度剪辑进入带波形编辑器的复核队列，修正学习为免调用 pattern

## 适用场景

- 自动剪辑订阅播客中的赞助与推广段落
- 把 YouTube 频道转成去广告的播客 feed
- 在自建服务器上离线批量处理媒体并重新发布 RSS

## 场景标签

 · 领域:媒体处理/自托管服务

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, a second pass verifies the cut, and an optional reviewer (it needs an LLM pro
> L27: - Or no LLM at all. With the provider set to None, MinusPod uses audio cues, fingerprints, text patterns, the cross

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 539 --> 627
    line [546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620]
```

2026-11-15 546 → 2026-12-14 620（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b8efaba8710d` · [字段定义](../../DATASET.md)*
