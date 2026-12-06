# pickeld/pick-a-recipe

⭐ 60 · Python · 推送 2026-12-04 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**从 TikTok/YouTube/Instagram 视频提取食谱并导入自托管菜谱管理器**

Python/Flask 自托管应用：用 yt-dlp 下载社交平台视频，经 faster-whisper 转录语音，用视觉 LLM 抽取画面中的食材与步骤文本，再由配置的 AI 提供方生成结构化食谱，可自动导入 Tandoor 或 Mealie；含营养与份量估算（数据来自 Open Food Facts）、带实时进度的 Web UI、账号认证与 OIDC 单点登录、PWA 移动端分享入口。部署以 Docker Hub 镜像或 Docker Compose 为主，也可源码手动安装；运行需 Python 3.11+ 与 FFmpeg，并需配置 OpenAI/Gemini/Anthropic 或 OpenAI 兼容端点的 API key。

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

- 下载视频→语音转录→画面文字抽取→生成结构化食谱的完整流水线
- 支持 OpenAI、Gemini、Anthropic 及任意 OpenAI 兼容端点（OpenRouter、Groq、本地 Ollama）
- 自动导入 Tandoor 与 Mealie 自托管菜谱管理器
- 支持本地账号与 OIDC 单点登录（Authentik、Keycloak 等），提供 PWA 移动端

## 适用场景

- 把刷到的短视频菜谱自动存进自己的 Tandoor/Mealie
- 从无声视频画面里抽取食材与步骤文字
- 自托管部署并让家庭成员各自管理提取历史

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: Extract recipes from social media videos (TikTok, YouTube, Instagram, etc.) and automatically import them into your
> L18: 2. **Transcribes audio** using Whisper AI (via `faster-whisper`)
> L20: 4. **Generates structured recipes** using an AI provider you configure (OpenAI, Google Gemini, Anthropic, or any Op

## 星数曲线

```mermaid
xychart-beta
    title "pickeld/pick-a-recipe 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06"]
    y-axis "stars" 50 --> 61
    line [51, 55, 56, 57, 58, 59, 60, 60]
```

2026-11-06 51 → 2026-12-06 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b78e91c0d12d` · [字段定义](../../DATASET.md)*
