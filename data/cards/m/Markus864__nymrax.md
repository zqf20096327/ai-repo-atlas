# Markus864/nymrax

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Markus864/nymrax) · 个人维护

**在本地机器运行 19 个 AI 专员的自托管个人 AI 团队**

自托管的个人 AI 编排系统：以 11 个部门、19 个 CrewAI 角色代理加 LangGraph 主代理组成团队，可写内容、管社媒、清邮件日历、派发编码代理、看摄像头、语音对话，并把记忆存入 Obsidian。路由器按角色分派请求，每个角色可选云模型或 Ollama 本地模型，带跨厂商复核与降级后备链。通过 Slack、电话、语音、视频、终端或 MCP/API 交互。提供安装脚本、手动源码安装与 docker compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 CrewAI 角色代理分属 11 个部门，外加 LangGraph 主代理循环
- 路由器将请求分派到 CrewAI/LangGraph/视觉/编码代理，各角色可配不同模型
- 本地语音（faster-whisper）与云语音（ElevenLabs/Kokoro），摄像头理解与烟雾报警声识别
-  Obsidian 作为可搜索的第二大脑记忆层

## 适用场景

- 在 Slack 上让 AI 团队全天候运营社媒内容并复核发布
- 让多个编码代理（Claude Code/Codex 等）一句话接手代码修改
- 用本地模型免费跑整套系统并管理家庭摄像头
- 每天早晨在 Slack 收到日程、邮件与新闻简报

## 场景标签

`AI 助手` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L70: Under the hood, Nymrax orchestrates a whole fleet of AI. A router reads every request and hands it to
> L84: |**Main agent**|LangGraph loop with native tool calling, self-correction, sessions that survive restarts|Claude, GP
> L157: **Models:** Ollama, Anthropic, OpenAI, Gemini, OpenRouter, any OpenAI-compatible server, the Claude CLI ·

## 星数曲线

```mermaid
xychart-beta
    title "Markus864/nymrax 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 3 --> 9
    line [4, 6, 7, 8, 8]
```

2026-12-18 4 → 2026-12-24 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1ad8a8c7816b` · [字段定义](../../DATASET.md)*
