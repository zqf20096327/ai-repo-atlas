# Valtora/Nojoin

⭐ 89 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录服务：浏览器录制会议、本地转写、MCP 供 AI 读写**

部署在自有服务器上的会议笔记应用：通过浏览器录制 Meet、Teams 与 Zoom 会议音频（无机器人入会），在本机硬件上完成转写与说话人声纹识别。内置 MCP server 向 Claude、ChatGPT 等客户端提供 40 个工具，可搜索会议、修改听错的行、将行动项归档为任务。笔记生成可走 API 提供商、自有订阅或同机 Ollama 本地处理。以 Docker Compose 部署，提供托管版（每人每月 £24.99 起），AGPLv3 许可，内置遥测可在设置或 .env 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器录制 Meet/Teams/Zoom，无机器人入会，音频留在本地
- MCP server 提供 40 个工具（23 个写入类）供 AI 客户端读写会议库
- 说话人声纹跨会议识别，可人工修正并重建
- 支持 API 提供商、Claude/ChatGPT 订阅或 Ollama 本地三种笔记生成路径

## 适用场景

- 在自有服务器上记录并转写团队在线会议
- 让 Claude/ChatGPT 通过 MCP 搜索、整理与修改会议记录
- 分析会议发言时长占比与对话轮替等音频指标
- 将会议行动项自动整理为任务并同步日历

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L1: Nojoin: open-source meeting notes on a server you own. Records Meet, Teams and Zoom from your browser, with no bot i
> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 40 tools

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 85 --> 91
    line [86, 87, 89, 90, 89, 90, 89, 89]
```

2026-11-19 86 → 2026-12-18 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `db3f35584be8` · [字段定义](../../DATASET.md)*
