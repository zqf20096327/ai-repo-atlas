# ttlequals0/MinusPod

⭐ 626 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客广告移除服务器：播放前用转录+LLM剪掉广告**

自托管服务器，订阅 RSS、YouTube 播放列表或频道，在播放前移除广告并重新发布处理后的 feed。机制：本地（faster-whisper/Parakeet）或远程 API 转录，LLM 在转录文本中定位广告并由二次校验与审核队列确认边界，FFmpeg 执行剪切，Flask 发布修改后的 feed 与音频。用户的修正会沉淀为模式，重复广告无需再次调用 LLM。LLM 可设为 none，仅靠已学模式、AdSieve 模式与 SponsorBlock 标记运行。以 Docker 镜像（CPU/GPU 两种）分发，提供 Web UI、REST API 与加密备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 检测广告 + 二次校验 + 低置信度剪切进入带波形编辑器的审核队列
- 本地转录支持 faster-whisper 与 NVIDIA Parakeet，另有 whisper.cpp/Groq/OpenAI/OpenVINO 远程后端
- 用户修正沉淀为跨集模式，重复广告无需再次调用 LLM
- 支持 Claude、Ollama、OpenRouter、System One 及任意 OpenAI 兼容端点，可运行时切换

## 适用场景

- 自托管一个在播放前自动剪掉播客广告的服务
- 把 YouTube 频道或播放列表转成播客 feed 并按 SponsorBlock 标记剪切
- 在没有 LLM 或零 LLM 成本的条件下靠已学模式与 SponsorBlock 标记去广告

## 场景标签

 · 领域:媒体/播客工具

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, a second pass verifies the cut, and a reviewer (on by default for new install
> L26: - Anthropic, OpenRouter, Ollama, System One, or any OpenAI-compatible endpoint, switchable at runtime with per-stag

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 539 --> 631
    line [547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606, 608, 610, 611, 614, 618, 619, 620, 622, 624]
```

2026-11-17 547 → 2026-12-16 624（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0aaaaf942a42` · [字段定义](../../DATASET.md)*
