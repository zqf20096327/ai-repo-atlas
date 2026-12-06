# Valtora/Nojoin

⭐ 90 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Valtora/Nojoin) · [官网](https://www.nojoin.co.uk) · 组织维护

**自托管的会议记录与转录服务，无机器人入会**

Nojoin 是自托管应用：通过浏览器录制 Meet/Teams/Zoom 通话并在自有硬件上转录，无需机器人加入会议。内置 MCP 服务器提供 40 个工具，供 Claude/ChatGPT 读取与编辑会议库；支持跨会议声纹识别说话人、通话中的实时提问建议、基于音频的发言时长分析、日历同步、任务与 PDF/Word 导出。部署需 Docker Compose，推荐 NVIDIA GPU，CPU 模式可用但更慢；AGPLv3 许可，开发者另提供每月 24.99 英镑的托管运维服务。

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

- 内置 MCP 服务器，提供 40 个工具（23 个可写入）供 Claude/ChatGPT 操作会议库
- 浏览器录制 Meet/Teams/Zoom，无机器人入会，音频留在本地硬件
- 说话人声纹跨会议匹配，可修正并重建说话人库
- 支持 API 提供商、Claude/ChatGPT 订阅或本机 Ollama 完全本地处理

## 适用场景

- 在自己服务器上保存和检索会议记录与文档
- 让 AI 助手搜索会议、修正听错的内容、整理行动项
- 在不邀请机器人入会的前提下获得会议转录与纪要

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L8: Nojoin records your Meet, Teams and Zoom calls from the browser and transcribes them on your own hardware, so no bot
> L12: - **Your assistant works on your meetings.** A built-in MCP server gives Claude, ChatGPT and other clients 40 tools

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f6061744e158` · [字段定义](../../DATASET.md)*
