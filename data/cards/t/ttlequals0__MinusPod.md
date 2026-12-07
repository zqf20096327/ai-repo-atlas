# ttlequals0/MinusPod

⭐ 610 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客/YouTube 广告剔除服务器：播放前切掉广告**

自托管服务器，指向 RSS 订阅源、播放列表或频道后输出去广告后的 feed。流程为：本地转录（faster-whisper/Parakeet）或远程 API 转录，LLM 在转录文本中标记广告段，FFmpeg 执行切割，Flask 提供修改后的 feed 与音频；用户在审核队列中的修正会沉淀为模式，复检重复赞助商时无需再次 LLM 调用。LLM 提供商可选并可运行时切换，也可设为 None 完全不用 LLM（此时依赖音频线索、指纹、文本模式与 SponsorBlock）。部署需 Docker（amd64/arm64），NVIDIA GPU 可加速本地转录但非必需。仅限个人使用。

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

- LLM 检测广告 + 二次验证 + 可选审核员确认切割边界
- 用户修正沉淀为跨集模式，重复广告无需再次 LLM 调用
- 支持无 LLM 模式（音频线索、指纹、SponsorBlock）
- 重新生成 Podcasting 2.0 标签：转录、章节、AI 内容披露

## 适用场景

- 订阅播客时自动移除赞助商广告与自我推广片段
- 把 YouTube 频道或播放列表转为去广告的播客 feed
- 低置信度广告段在波形编辑器中人工复核并积累模式

## 场景标签

 · 领域:媒体/音频处理

## 证据(README 行号)

> L27: - Or no LLM at all. With the provider set to None, MinusPod uses audio cues, fingerprints, text patterns, the cross
> L53: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m
> L62: - An LLM: an Anthropic or OpenRouter API key, Ollama for local inference, a System One credential, or any OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 486 --> 621
    line [497, 536, 539, 542, 544, 545, 546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610]
```

2026-11-07 497 → 2026-12-07 610（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `70984365cfe0` · [字段定义](../../DATASET.md)*
