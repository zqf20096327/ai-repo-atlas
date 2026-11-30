# pickeld/pick-a-recipe

⭐ 59 · Python · 推送 2026-11-23 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**自托管用户：从视频提取食谱并导入食谱管理器**

Python/Flask 应用，使用 yt-dlp 下载 TikTok、YouTube、Instagram 等平台的视频，通过 faster-whisper 转录音频，用视觉 LLM 提取画面文字，再由配置的 AI 提供方生成结构化食谱，可选自动导入 Tandoor 或 Mealie。支持营养估算（内置表加 Open Food Facts 查询）、Web UI、用户认证（本地账户或 OIDC 单点登录）、Android 移动端与 PWA。部署推荐 Docker，也可源码运行；需要 FFmpeg 与至少一个 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频转录+画面文字提取+LLM 结构化食谱生成的完整流水线
- 支持 OpenAI、Gemini、Anthropic 及任意 OpenAI 兼容端点（含本地 Ollama）
- 自动导入 Tandoor/Mealie，营养估算基于 Open Food Facts
- 本地账户与 OIDC 单点登录两种认证模式，Android 应用与 PWA

## 适用场景

- 把社交媒体上的做菜视频转成结构化食谱存档
- 自动将视频食谱导入自托管的 Tandoor/Mealie
- 自建家庭食谱服务并支持手机分享直接导入

## 场景标签

 · 领域:生活工具/自托管应用

## 证据(README 行号)

> L15: Pick-a-Recipe is a Python application that:
> L20: 4. **Generates structured recipes** using an AI provider you configure (OpenAI, Google Gemini, Anthropic, or any Op
> L40: - An API key for OpenAI, Google Gemini or Anthropic — or any OpenAI-compatible endpoint (OpenRouter, Groq, a local 

## 星数曲线

```mermaid
xychart-beta
    title "pickeld/pick-a-recipe 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 50 --> 60
    line [52, 53, 51, 55, 56, 57, 58, 59, 59]
```

2026-10-28 52 → 2026-11-30 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d725541fdb13` · [字段定义](../../DATASET.md)*
