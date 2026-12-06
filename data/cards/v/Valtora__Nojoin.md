# Valtora/Nojoin

⭐ 90 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录工具：浏览器录制并在本地转录**

自托管的开源会议笔记服务，从浏览器录制 Meet、Teams 和 Zoom 通话（无 bot 加入会议），在本机硬件上完成转录。内置 MCP 服务器向 Claude、ChatGPT 等客户端提供 40 个工具（其中 23 个可写入），支持跨会议说话人声纹识别、实时会议提示、音频统计分析，并支持日历同步、任务管理与多格式导出。AI 后端可用 API 提供商、已有订阅或本机 Ollama。Docker Compose 部署，推荐 NVIDIA GPU；另有开发者托管的付费托管版。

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

- 内置 MCP 服务器，提供 40 个工具供 Claude/ChatGPT 读取和编辑会议库
- 跨会议说话人声纹识别，可修正并重建说话人库
- 支持本机 Ollama 实现全本地处理，音频不出服务器
- 音频级分析：发言时长占比、轮流发言与重叠语音

## 适用场景

- 无会议 bot 地录制并转录线上会议
- 让 AI 助手搜索、订正会议记录并整理行动项
- 本地化处理保证会议音频不离开自己的服务器

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 40 tools
> L21: You need Docker with Compose. An NVIDIA GPU is strongly recommended (GTX 16 or RTX 20 series or newer, driver 580 o

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-06"]
    y-axis "stars" 84 --> 91
    line [85, 86, 87, 89, 90, 90]
```

2026-11-06 85 → 2026-12-06 90（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `87a2c27a3a63` · [字段定义](../../DATASET.md)*
