# Bredrumb/TomoriBot

⭐ 68 · TypeScript · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/Bredrumb/TomoriBot) · [官网](https://docs.tomoribot.app) · 个人维护

**自托管 Discord 个人 AI 助手：记忆、多人格、工具调用**

面向 Discord 的开源个人 AI 助手与角色扮演系统，灵感来自 SillyTavern 与已停用的 Clyde。提供持久记忆、可分享的多 Persona、MCP 服务器接入、网页搜索、定时任务、图像/视频/语音生成等工具能力。可通过斜杠命令在 Discord 内完成配置与权限管理。支持两种部署方式：Bun + PostgreSQL 的设置向导或 Docker Compose；亦支持本地 LLM 与本地语音模型的全本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Persona 支持与 SillyTavern 角色卡导入（/persona generate）
- 工具调用能力：网页搜索、定时提醒、表情包使用、图像/视频/语音生成
- 支持 MCP 服务器连接与本地模型/云端 API 两种路径
- 可全本地运行：本地 LLM、ComfyUI、本地搜索引擎与语音模型

## 适用场景

- 在 Discord 服务器中部署自托管 AI 助手
- 建立具备记忆和人格的 AI 角色扮演伙伴
- 通过 MCP 和工具调用让 bot 执行搜索、提醒、生成任务
- 不依赖云服务运行本地模型的 Discord bot

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: A self-hosted and customizable personal AI assistant/role-playing system for Discord with memory, multiple personas,
> L34: TomoriBot is a free and open-source personal AI assistant and role-playing system for Discord, inspired by SillyTav

## 星数曲线

```mermaid
xychart-beta
    title "Bredrumb/TomoriBot 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-25", "2026-11-29"]
    y-axis "stars" 57 --> 69
    line [59, 60, 62, 58, 66, 65, 66, 67, 68, 68]
```

2026-10-27 59 → 2026-11-29 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `500adbd03e51` · [字段定义](../../DATASET.md)*
