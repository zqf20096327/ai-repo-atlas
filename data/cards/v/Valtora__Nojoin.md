# Valtora/Nojoin

⭐ 89 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管会议记录：无机器人入会，本地转录并可接入 AI 管理笔记**

自托管的开源会议记录服务：在浏览器中录制 Meet、Teams、Zoom 通话，避免机器人加入会议，音频保留在自有服务器并在自有硬件上转录。内置 MCP 服务器向 Claude、ChatGPT 等客户端提供 40 个工具（23 个写入类），可检索会议与文档、修正识别错误的行、整理行动项。支持跨会议声纹识别说话人、实时会议提示、基于音频的发言时长统计、日历同步（Google/Outlook/Proton）与 PDF/Word/纯文本导出。通过 Docker Compose 部署，GPU 可选但 CPU 模式转录较慢；另提供开发者托管部署服务（按人月付费）。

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

- 内置 MCP 服务器提供 40 个工具，供 Claude/ChatGPT 等客户端读取与编辑会议库
- 浏览器录制 Meet/Teams/Zoom，无机器人入会，音频保留在自有硬件
- 说话人声纹跨会议匹配，可修正并重建说话人库
- 支持 API 提供商、Claude/ChatGPT 订阅或本机 Ollama 做笔记生成

## 适用场景

- 自托管会议记录且音频不出服务器
- 让 AI 助手检索会议、修正转写、整理任务
- 无 GPU 环境下外接转写服务处理会议

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 40 tools
> L21: You need Docker with Compose. An NVIDIA GPU is strongly recommended (GTX 16 or RTX 20 series or newer, driver 580 o

## 星数曲线

```mermaid
xychart-beta
    title "Valtora/Nojoin 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-28"]
    y-axis "stars" 88 --> 91
    line [89, 90, 89, 90, 89, 89]
```

2026-11-29 89 → 2026-12-28 89（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `244f70f680ff` · [字段定义](../../DATASET.md)*
