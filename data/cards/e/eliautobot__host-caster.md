# eliautobot/host-caster

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/eliautobot/host-caster) · [官网](https://host-caster.com) · 个人维护

**自托管个人电台：AI 主持人在歌曲间播报音乐、天气与日程**

把本地或在线音乐源变成带 AI 主持人的网络电台：歌曲间插播由用户自定义人设的主持人串词，内容来自曲目、天气、日历、邮件、RSS、Notion 等，支持多主持人对话、来电/留言互动与记忆功能。音乐源覆盖本地文件、Subsonic/Navidrome、网络电台、YouTube、Spotify。以 Docker 或 Node.js 自托管，另有 PWA、Android/iOS 与 Electron 桌面端；未接 AI 时主持人读预设脚本保证不断播。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每电台最多四位可自定义人设的 AI 主持人，支持多主持对话与 call-in 互动
- 主持人大脑可选 ChatGPT 套餐、多家云端 API 或本地运行时（Ollama/llama.cpp/vLLM 等）
- 语音支持设备离线语音、OpenAI、ElevenLabs 及本地 TTS（Kokoro、Chatterbox、Qwen3-TTS 等）
- 一套代码产出 Web/PWA、Android、iOS、Windows/macOS/Linux 桌面端

## 适用场景

- 把自己的音乐库变成有 DJ 串场的个人电台
- 让电台主持人播报我的日程、邮件和新闻提醒
- 用本地模型和本地 TTS 在无云服务下运行电台

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L12: Host-Caster turns your music into a personal radio station. Between songs, AI hosts you create break in like real
> L54: **Brains and voices, your choice**
> L106: **A real player**

## 星数曲线

```mermaid
xychart-beta
    title "eliautobot/host-caster 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `28c688f859e9` · [字段定义](../../DATASET.md)*
