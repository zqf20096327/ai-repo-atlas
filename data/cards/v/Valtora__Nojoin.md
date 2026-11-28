# Valtora/Nojoin

⭐ 89 · Python · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录服务：浏览器录制、本地转写、MCP 接入助手**

自托管的会议笔记服务：从浏览器录制 Meet、Teams、Zoom 会议并在自有硬件上转写，无 bot 加入通话。内置 MCP 服务器向 Claude、ChatGPT 等客户端提供 32 个工具（19 个为写入），支持跨会议声纹识别说话人、通话中实时提示、音频统计（发言时长、轮次、重叠语音）、日历同步与 PDF/Word/纯文本导出。依赖 Docker Compose 部署，推荐 NVIDIA GPU；另提供开发者托管运维服务（每人每月 £24.99）。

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

- 内置 MCP 服务器，向 Claude/ChatGPT 客户端提供 32 个工具（19 个写入）
- 声纹跨会议识别说话人，可修正并重建说话人库
- 本地转写，无 bot 加入通话，音频留在本地
- 通话中的 Meeting Edge：提示问题、标记遗漏、解释术语

## 适用场景

- 自托管录制并转写线上会议，规避会议 bot
- 让 Claude/ChatGPT 通过 MCP 检索和编辑会议笔记库
- 分析会议发言时长与对话轮次
- 与 Google/Outlook 日历同步并导出会议纪要

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 32 tools
> L14: - **Notes from the model you choose:** an API provider, your existing Claude or ChatGPT subscription, or Ollama on 

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-28"]
    y-axis "stars" 84 --> 90
    line [85, 86, 85, 86, 87, 89, 89]
```

2026-10-26 85 → 2026-11-28 89（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ffa66455e1dc` · [字段定义](../../DATASET.md)*
