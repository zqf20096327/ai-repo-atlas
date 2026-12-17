# ttlequals0/MinusPod

⭐ 626 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客/YouTube 去广告服务器：播放前剪掉广告**

自托管服务器，订阅 RSS 播客源或 YouTube 频道/播放列表，在用户播放前完成广告识别与剪除：音频先经 faster-whisper、Parakeet 或远程 API 转写，LLM 在转写文本中标记广告段并经二次校验与人工复核确认，FFmpeg 执行剪除，重新生成带 Podcasting 2.0 标签的 RSS 供播客客户端订阅。LLM 提供商运行时可切换，也可设为 none 仅依赖已学习模式与 SponsorBlock 标记。通过 Docker Compose 部署，提供 Web UI、REST API 与加密备份。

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

- LLM 检测 + 二次校验 + 复核队列三段式广告识别，检测分类含赞助/互推/自推/片头尾
- 用户修正沉淀为跨集广告模式，重复广告无需再次 LLM 调用
- 本地转写支持 faster-whisper 与 NVIDIA Parakeet，也可走远程 API
- 支持 YouTube 播放列表转播客源，按 SponsorBlock 标记剪除

## 适用场景

- 订阅播客时自动剪除赞助广告与互推片段
- 把 YouTube 频道转成去广告的音频播客源
- 零 LLM 成本运行，仅用已学模式与社区标记剪广告
- 在自有服务器上管理多个播客源的处理与分发

## 场景标签

 · 领域:媒体/播客处理

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L27: - Or no LLM at all. With the provider set to None, MinusPod cuts only ads it already knows: learned patterns, AdSie
> L64: - With an LLM (recommended for regular podcast feeds): the LLM reads the transcript and finds ads on any show from 

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 538 --> 634
    line [546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626]
```

2026-11-18 546 → 2026-12-17 626（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7134707272cd` · [字段定义](../../DATASET.md)*
