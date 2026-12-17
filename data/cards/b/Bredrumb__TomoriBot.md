# Bredrumb/TomoriBot

⭐ 71 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Bredrumb/TomoriBot) · [官网](https://docs.tomoribot.app) · 个人维护 · 中文 README

**自托管 Discord 个人 AI 助手：记忆、多人格、工具调用**

开源的 Discord 个人 AI 助手与角色扮演系统，受 SillyTavern 与 Clyde 启发。功能包括持久跨频道记忆、可导出/导入的人格卡（支持转换 SillyTavern 卡片）、网页搜索、定时任务、图像/视频/语音生成、MCP 服务器连接、斜命令配置界面。支持云端 API 与本地模型，可完全本地化部署（本地 LLM、ComfyUI、本地语音模型、加密数据库）。提供公共邀请 bot 或自行搭建两种使用方式，需 Bun v1.4.5+、PostgreSQL 或 Docker 及 Discord bot token。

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

- 多人格系统：人格可创建、导出分享，支持转换 SillyTavern 角色卡
- 持久记忆与跨频道/服务器上下文保持
- 完全本地部署路径：本地 LLM + ComfyUI + 本地语音/搜索模型
- 斜命令与交互菜单在 Discord 内完成全部配置，支持连接 MCP 服务器

## 适用场景

- 给 Discord 服务器加一个有人格、能记住成员对话的 AI 伙伴
- 在 Discord 里做角色扮演或多人格互动
- 自托管一个不依赖云服务的本地 AI 助手
- 配置定时提醒、网页搜索、语音/图像生成等工具能力

## 场景标签

`AI 助手` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L9: A self-hosted and customizable personal AI assistant/role-playing system for Discord with memory, multiple personas,
> L34: TomoriBot is a free and open-source personal AI assistant and role-playing system for Discord, inspired by SillyTav
> L52:  TomoriBot can run itself and its encrypted database on your own PC, with a local LLM for conversations, ComfyUI fo

## 星数曲线

```mermaid
xychart-beta
    title "Bredrumb/TomoriBot 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 65 --> 72
    line [66, 67, 68, 69, 70, 71, 70, 71, 71]
```

2026-11-18 66 → 2026-12-17 71（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9424237d2927` · [字段定义](../../DATASET.md)*
