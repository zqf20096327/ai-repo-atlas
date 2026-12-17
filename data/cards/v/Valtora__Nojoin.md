# Valtora/Nojoin

⭐ 89 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录服务：浏览器录制、本地转录、无机器人入会**

以 Docker Compose 部署的自托管服务，从浏览器录制 Meet、Teams 与 Zoom 通话并在自有硬件上转录，无机器人加入会议。内置 MCP 服务器向 Claude、ChatGPT 等客户端提供 40 个工具（23 个可写入），可搜索、修订转录并整理行动项；支持跨会议声纹识别说话人、日历同步、按音频统计发言时长，以及 PDF/Word/纯文本导出。AI 可走 API 提供商、Claude/ChatGPT 订阅或本机 Ollama。转录建议 NVIDIA GPU；CPU 模式较慢，或改用外部语音转文本端点。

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

- 内置 MCP 服务器提供 40 个工具（23 个可写入）供 AI 客户端操作会议库
- 跨会议说话人声纹匹配，可人工校正并重建
- AI 路径可选 API 提供商、Claude/ChatGPT 订阅或本机 Ollama
- 基于音频的发言时长、轮替与重叠统计

## 适用场景

- 自托管记录线上会议并生成转录与纪要
- 让 Claude/ChatGPT 通过 MCP 搜索和编辑会议记录
- 无 GPU 或注重隐私的环境下用 Ollama 做全本地处理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L14: - **Notes from the model you choose:** an API provider, your existing Claude or ChatGPT subscription, or Ollama on 
> L21: You need Docker with Compose. An NVIDIA GPU is strongly recommended (GTX 16 or RTX 20 series or newer, driver 580 o

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 85 --> 91
    line [86, 87, 89, 90, 89, 90, 89]
```

2026-11-18 86 → 2026-12-17 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `562a7ee1a9b9` · [字段定义](../../DATASET.md)*
