# ttlequals0/MinusPod

⭐ 606 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ttlequals0/MinusPod) · [官网](minuspod.app) · 个人维护

**自托管播客去广告服务器：播放前由 LLM 剪除广告**

自托管服务器，订阅 RSS 播客或 YouTube 频道，在播放前完成去广告：本地（faster-whisper/Parakeet）或远程 API 转录文本，LLM 标记广告段并由二次校验确认边界，FFmpeg 完成剪切后重新发布 RSS 供播客客户端订阅。支持按 feed 配置处理模式（remove/beep/keep/章节标记），用户修正会沉淀为跨集模式以捕获重复赞助商而无需再次调用 LLM。可用 Docker 在 amd64/arm64 部署，LLM 提供商可运行时切换，也可设为 none 完全不用 LLM（此时依赖音频线索与 SponsorBlock）。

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

- 转录+LLM 标记+二次校验+可选人工复核队列（含波形编辑器）的检测管线
- 本地转录支持 faster-whisper 与 NVIDIA Parakeet（GPU/CPU），远程支持 whisper.cpp、Groq、OpenAI、OpenVINO
- 可运行时切换 Anthropic/OpenRouter/Ollama/System One/OpenAI 兼容端点，支持 A/B 路由与故障切换
- 提供 Web UI、REST API、加密备份、每调用粒度的 LLM 成本账本

## 适用场景

- 订阅播客 RSS 自动去除赞助商广告后收听
- 把 YouTube 频道转为去广告的音频播客 feed
- 本地推理环境下自托管管理个人播客库

## 场景标签

 · 领域:媒体/播客工具

## 证据(README 行号)

> L3: MinusPod is a self-hosted server that strips ads from podcasts and YouTube shows before you hit play. Point it at an
> L18: - An LLM finds ads in the transcript, a second pass verifies the cut, and an optional reviewer (it needs an LLM pro
> L53: The transcriber turns the episode into text, an LLM marks the ad segments, FFmpeg cuts them, and Flask serves the m

## 星数曲线

```mermaid
xychart-beta
    title "ttlequals0/MinusPod 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 487 --> 616
    line [519, 497, 536, 539, 542, 544, 545, 546, 547, 546, 549, 551, 554, 557, 565, 588, 589, 591, 594, 600, 602, 606]
```

2026-11-02 519 → 2026-12-05 606（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `95ed75cf42ed` · [字段定义](../../DATASET.md)*
