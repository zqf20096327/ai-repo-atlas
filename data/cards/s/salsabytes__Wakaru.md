# salsabytes/Wakaru

⭐ 12 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/salsabytes/Wakaru) · 个人维护

**基于 Baileys 的 WhatsApp 多功能机器人，含 AI 对话模式**

以 TypeScript 直接运行在 Node.js 上的 WhatsApp 机器人，无需构建步骤。功能覆盖聊天、多平台媒体下载、贴纸制作、群组管理与提醒等工具；`.ai` 模式支持对话、按聊天记忆上下文、并通过 `@run:` 执行机器人命令，owner 模式可对仓库 src/test/docs 目录做带校验和自动回滚的检查与编辑。AI 后端为 Wakafy AI API，内置公共 key。轻量设计可在 Termux 无 root 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `.ai` 智能体模式：对话记忆 + `@run:<cmd>` 执行机器人命令
- Owner 模式可检查/编辑仓库，写入经 typecheck/test 验证并自动回滚
- 支持 YouTube/TikTok/Instagram 等 10 个平台的媒体下载
- 可在 Termux 无 root 运行；核心功能无需 yt-dlp/ffmpeg

## 适用场景

- 在 WhatsApp 里接入 AI 对话助手
- 下载 YouTube/TikTok 等平台媒体并制作贴纸
- 管理 WhatsApp 群组的成员、反链接与欢迎消息
- 在手机 Termux 上低成本运行个人机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **“To understand.”** — a tiny WhatsApp bot built on Baileys + TypeScript.
> L18: - **Agentic AI (`.ai`)** — chat, remember per-chat context, and run bot commands with `@run:<cmd>`. Owner mode can 

## 星数曲线

```mermaid
xychart-beta
    title "salsabytes/Wakaru 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-06 11 → 2026-12-23 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `94659b959280` · [字段定义](../../DATASET.md)*
