# AleksaMCode/couchcall

⭐ 8 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AleksaMCode/couchcall) · 个人维护

**自托管 Telegram 机器人：发消息即可把影视加入媒体库**

自托管的家庭服务器影视自动化栈：Telegram 消息经 Go relay 转发到 n8n 工作流，由通过 OpenRouter 访问的模型解析想看的影片/季/集（支持英文与塞尔维亚语），再调用 Radarr/Sonarr/Prowlarr/qBittorrent 完成查找、下载与归档，并在聊天中回报下载进度与结果；Bazarr 负责字幕，可选工作流支持字幕翻译与基于语音转写的字幕生成。仅主动外连、无需开放端口，任何监视库文件夹的媒体服务器（如 Plex/Jellyfin）均可配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- n8n 六条工作流覆盖请求解析、事件回报、进度跟踪、库列表与字幕处理
- 可选 transcriber 服务：ffmpeg 抽取音轨+语音转写模型生成字幕
- 可选 MCP 服务器把机器人能力以 MCP 工具暴露给本地 LLM 客户端
- relay 仅主动外连，媒体服务器无需暴露到互联网

## 适用场景

- 在 Telegram 里发消息把影片或剧集加进家庭媒体库
- 追踪下载进度并在下载完成/失败时收到通知
- 为无字幕的影片生成或翻译字幕

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Couchcall** is a self-hosted Telegram bot that turns a message like "get me Metropolis" into a film or TV episode
> L44: - **n8n**: runs the workflow that handles each message (`n8n/workflows/`). A model, reached through OpenRouter, wor

## 星数曲线

```mermaid
xychart-beta
    title "AleksaMCode/couchcall 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-31 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `64143a7a7121` · [字段定义](../../DATASET.md)*
