# naqashafzal/AI-Content-Studio

⭐ 1,024 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/naqashafzal/AI-Content-Studio) · [官网](http://ai.nullpk.com) · 个人维护

**给内容创作者的开源自托管 AI 视频生产与 YouTube 自动发布工具**

Next.js + FastAPI 两层本地全栈应用，覆盖从选题到发布的流程：通过 Google News RSS/Wikipedia/HackerNews 做带来源引用的趋势与事实研究，7 个专职 Agent 组成监督式多智能体流水线规划、质检（低于 80/100 自动重写）并生成逐场景分镜；Edge-TTS 配音、FFmpeg GPU 编码渲染 MP4，产出标题/缩略图/章节并 OAuth 上传 YouTube。本地优先路由到 Ollama，可选接入 Gemini/Claude/OpenAI/OpenRouter 等云 API，设 24 小时 SQLite 缓存与美元预算上限；另有多语言配音、保留率模拟、系列连续性保险库等 15 个工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体生产流水线：规划、质检自愈重写与逐场景分镜编辑
- 本地优先模型路由（Ollama/Edge-TTS/Whisper）与 24h SQLite 响应缓存、USD 预算上限
- 基于 Google News RSS/Wikipedia/HackerNews 的带引用事实研究，无需搜索 API key
- 8 语言多语言配音、5 人格观众保留率模拟、OAuth 自动上传 YouTube

## 适用场景

- 自动批量生成短视频并一键发布到 YouTube
- 为本地硬件上零成本运行视频生产流程寻找方案
- 把已有脚本多渠道改写为章节、推文、LinkedIn 帖等 10 种内容
- 多语言配音与本地化以触达全球观众

## 场景标签

`视频生成` `AI 写作` `工作流自动化` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L50: 2. **Supervisory Multi-Agent Direction** — Specialized AI agents (`StrategyAgent`, `TrendDiscoveryAgent`, `Research
> L52: 4. **FrugalGPT Local-First & Zero-Waste Credit Guard** — Runs locally via **Ollama**, **Edge-TTS**, **Whisper / fas
> L93: AI Content Studio is a **2-tier local full-stack engine**: a responsive **Next.js 16 (Turbopack)** web interface on

## 星数曲线

```mermaid
xychart-beta
    title "naqashafzal/AI-Content-Studio 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 920 --> 1033
    line [929, 930, 934, 940, 944, 946, 950, 956, 957, 958, 960, 964, 970, 976, 983, 988, 991, 995, 999, 1000, 1003, 1014, 1019, 1024, 1024]
```

2026-11-12 929 → 2026-12-11 1,024（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `9d36f56fa1c7` · [字段定义](../../DATASET.md)*
