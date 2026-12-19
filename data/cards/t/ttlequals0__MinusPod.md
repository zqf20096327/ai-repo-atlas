# ttlequals0/MinusPod

⭐ 640 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](https://minuspod.app) · 个人维护

**自托管播客/YouTube 去广告服务器，播出前剪掉广告**

自托管服务器：订阅 RSS 播客或 YouTube 频道/播放列表，先本地转写音频（faster-whisper、Parakeet 或远程 API），由 LLM 在文稿中标记广告段并用 FFmpeg 剪切，再以改写后的 RSS feed 提供无广告音频。检测支持二审校验、音频线索佐证、人工复核队列；用户修正会沉淀为跨集模式，重复广告无需再调用 LLM。可配 Anthropic、OpenRouter、Ollama、System One 或任意 OpenAI 兼容端点，也可设为无 LLM 模式仅按已知模式与 SponsorBlock 标记剪切。提供 Docker 镜像与 Apple silicon Mac 应用，MIT 许可。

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

- LLM 检测广告+二次校验，人工修正沉淀为跨集模式后无需再调 LLM
- 支持有/无 LLM 两种运行模式，provider 可运行时切换并按阶段选模型
- 本地转写：faster-whisper（默认）或 NVIDIA Parakeet，也可走远程 API
- Docker（CPU/GPU 镜像）与 macOS 应用两种部署方式

## 适用场景

- 自托管生成无广告的播客 RSS feed 给播客客户端订阅
- 把 YouTube 频道/播放列表转成播客并按 SponsorBlock 标记剪切
- 本地转写+本地 Ollama 实现零 API 成本的去广告流水线

## 场景标签

 · 领域:媒体/音频工具

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L27: - Or no LLM at all. With the provider set to None, MinusPod cuts only ads it already knows: learned patterns, AdSie

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 544 --> 637
    line [551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624, 626, 627, 630]
```

2026-11-20 551 → 2026-12-19 630（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1b47dbf75569` · [字段定义](../../DATASET.md)*
