# Vanszs/Tiktok-Agentic-Video

⭐ 60 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Vanszs/Tiktok-Agentic-Video) · 个人维护

**面向印尼 TikTok 联盟营销的多 Agent 自动视频生产与发布系统**

基于 LangGraph 的 8 Agent 系统（1 Supervisor + 7 Worker），自动化 TikTok Shop 联盟视频的选品调研、印尼语脚本撰写、SEO 文案、AI 视频合成、合规预检与发布/导出全流程。视频默认经 Fliq 调用 Seedance，可选 Kling v2.6 Pro；配音用 ElevenLabs，字幕与混音经系统 FFmpeg 处理；发布走 TikTok Content Posting API v2 或手动导出包。支持 --dry-run 离线模式；面向印尼市场，含 BPOM/TikTok 合规门禁与 KPI 分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 Agent LangGraph 流水线：调研→策略→脚本→QA→SEO→生产→发布→分析
- 默认 Seedance via Fliq，可选 Kling v2.6 Pro 与 ElevenLabs 印尼语配音
- PF-01..PF-05 合规预检门禁与 AIGC 披露、硬阻断导出
- --dry-run 离线确定性运行与成本追踪

## 适用场景

- 批量制作 TikTok Shop 印尼联盟带货短视频
- 对视频文案与发布做 BPOM/平台合规预检
- 用 KPI 指标（CTR/CVR/ROAS）迭代视频变体

## 场景标签

`多智能体` `AI 写作` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Multi-Agent AI System that researches, scripts, produces, validates, and publishes TikTok Shop Affiliate videos — b
> L38: **TikTok Viral Factory** is a production-hardened **8-agent LangGraph system** (all Phases 1–8 implemented, **458 p
> L141: |**LLM**|OpenAI-compatible (`gpt-6-luna` default)|Works with OpenAI, DeepSeek, Gemini, Groq, Ollama (`localhost` k

## 星数曲线

```mermaid
xychart-beta
    title "Vanszs/Tiktok-Agentic-Video 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 61
    line [50, 51, 52, 54, 56, 57, 58, 59, 60, 60]
```

2026-12-05 50 → 2027-01-02 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a7606986fc58` · [字段定义](../../DATASET.md)*
