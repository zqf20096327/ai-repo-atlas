# salsabytes/Wakaru

⭐ 12 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/salsabytes/Wakaru) · 个人维护

**WhatsApp 聊天机器人：带长期记忆与可执行命令的 AI 对话**

基于 Baileys 与 TypeScript、直接运行于 Node.js（无构建步骤）的 WhatsApp 机器人。核心是 `.ai` 智能体模式：可对话、记忆上下文、通过 `@run:<cmd>` 执行机器人命令；属主模式可在沙盒（src/test/docs）内读取与编辑本仓库，校验失败自动回滚。长期记忆以 SQLite 存储，含滚动摘要、用户事实与 FTS5 关键词召回；另有亲和度系统、多平台下载器、贴纸与群管理工具。LLM 后端为 Wakafy AI API，内置公共 key。可在 Termux 无 root 运行。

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

- `.ai` 智能体模式：对话并可调用机器人命令与仓库编辑工具
- SQLite 长期记忆：滚动摘要、用户事实与 FTS5 召回
- 亲和度/心情系统随用户交互等级改变 AI 人格
- 支持 YouTube/TikTok/Instagram 等多平台下载与贴纸制作

## 适用场景

- 在 WhatsApp 里与带记忆的 AI 助手长期聊天
- 用自然语言让 AI 代为执行机器人命令与管理群组
- 在手机 Termux 上低成本运行个人 WhatsApp 机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **“To understand.”** — a tiny WhatsApp bot built on Baileys + TypeScript.
> L18: - **Agentic AI (`.ai`)** — chat, remember context, and run bot commands with `@run:<cmd>`. Owner mode can inspect/e

## 星数曲线

```mermaid
xychart-beta
    title "salsabytes/Wakaru 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-22", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-06 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c0803c2eeb99` · [字段定义](../../DATASET.md)*
