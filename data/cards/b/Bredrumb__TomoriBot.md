# Bredrumb/TomoriBot

⭐ 92 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Bredrumb/TomoriBot) · [官网](https://tomoribot.app) · 个人维护

**自托管 Discord 个人 AI 助手：记忆/人设/工具调用**

面向 Discord 服务器的自托管开源个人 AI 助手与角色扮演系统，灵感来自 SillyTavern 与已停用的 Clyde。核心机制包括：跨频道/服务器持久记忆、可导入导出并兼容 SillyTavern 角色卡的多 Persona 系统、斜杠命令与交互菜单完成全部配置（模型、MCP 服务器、权限、用量限制）、语音频道实时对话，以及完全本地化部署路径（本地 LLM、ComfyUI 图像/视频生成、本地语音模型、加密数据库）。支持云端 API 与本地模型两种接入方式。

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

- 持久记忆跨频道/服务器保留上下文
- 多 Persona 支持，可导入并转换 SillyTavern 角色卡
- 完全本地部署：本地 LLM、ComfyUI、本地语音与搜索，无需云服务商
- 语音频道实时对话，支持主动打断与发起话题

## 适用场景

- 在 Discord 服务器里部署一个可自定义的对话助手或角色扮演伙伴
- 不依赖云端、在自己电脑上跑通 LLM 对话与图像/语音生成
- 为服务器创建多个有独立记忆与日程的 Persona 并让它们互动

## 场景标签

`AI 助手` `RAG` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: A self-hosted and customizable personal AI assistant/role-playing system for Discord with memory, multiple personas,
> L34: TomoriBot is a free and open-source personal AI assistant and role-playing system for Discord, inspired by SillyTav
> L52:  TomoriBot can run itself and its encrypted database on your own PC, with a local LLM for conversations, ComfyUI fo

## 星数曲线

```mermaid
xychart-beta
    title "Bredrumb/TomoriBot 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 66 --> 94
    line [68, 69, 70, 71, 70, 71, 75, 86, 88, 90, 91, 92, 92]
```

2026-12-02 68 → 2026-12-31 92（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `455f0a19c283` · [字段定义](../../DATASET.md)*
