# ttlequals0/MinusPod

⭐ 591 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管服务器：在播放前去除播客与 YouTube 节目中的广告**

订阅 RSS 源、YouTube 播放列表或频道后，先本地或远程转录音频（faster-whisper/Parakeet/whisper.cpp/Groq 等），由 LLM 标记广告段并由 FFmpeg 剪切，再重新发布去除广告的 RSS 播放流。检测结果带类别与每源动作（删除/静音/保留/章节），低置信度剪切进入波形审核队列，用户修正沉淀为跨集模式，重复广告无需再次 LLM 调用。LLM 可选（LLM_PROVIDER=none 时用音频线索、指纹与 SponsorBlock 运行），需 Docker 部署，提供 Web UI、REST API 与加密备份。声明仅限个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 检测广告 + 二次验证 + 可选审核者确认边界
- 修正沉淀为跨集模式，重复广告无需再次 LLM 调用
- LLM 可完全关闭，改用音频线索、指纹与 SponsorBlock
- Podcasting 2.0 标签再生，含转录、章节与 AI 内容披露

## 适用场景

- 订阅播客 RSS，播放前自动剪掉赞助片段
- 把 YouTube 频道转成无广告的播客源
- 在审核队列中用波形编辑器微调低置信度剪切点

## 场景标签

 · 领域:媒体/内容处理

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L27: - Or no LLM at all. With the provider set to None, MinusPod uses audio cues, fingerprints, text patterns, the cross
> L61: - Docker on an amd64 or arm64 host. An NVIDIA GPU speeds up local transcription but is not required.

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 488 --> 600
    line [507, 509, 512, 513, 515, 519, 497, 536, 539, 542, 544, 545, 546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591]
```

2026-10-28 507 → 2026-11-30 591（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1e5222382d15` · [字段定义](../../DATASET.md)*
