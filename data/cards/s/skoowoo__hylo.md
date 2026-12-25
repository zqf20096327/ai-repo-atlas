# skoowoo/hylo

⭐ 114 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/skoowoo/hylo) · [官网](https://skoo.build/apps/hylo) · 个人维护 · 中文 README

**内置个人 AI 的本地笔记应用：笔记自动编译为上下文**

Hylo 是一款带内置个人 AI 的笔记应用：笔记以 Markdown 文件存放在本地 vault，AI 将笔记与网页剪藏编译为知识 wiki（/_knowledge/）和个人记忆（/_memory/），对话时自动注入这些上下文；Bot 可在笔记到达或定时触发时自主执行任务，支持通过 WeChat/Discord/Telegram 交互，可从 GitHub 添加技能扩展。架构为单个 Go 二进制（内置 SQLite 与全文索引），桌面端、CLI、聊天频道与浏览器剪藏扩展均通过 HTTP 与之通信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 将笔记编译为结构化上下文：知识 wiki 与个人记忆，以 Markdown 存于用户 vault
- Bot 可在笔记到达或按计划自主执行，支持添加技能
- 直接对接用户选择的服务商（DeepSeek、Anthropic、OpenAI、Gemini 或任意 OpenAI 兼容端点）
- 单 Go 二进制内置 SQLite 与全文索引，数据留在本机

## 适用场景

- 在本地管理笔记并让 AI 基于个人知识回答与执行任务
- 自动剪藏网页并编译进知识库与记忆
- 通过微信/Discord/Telegram 与个人 AI 对话
- 与 Obsidian 共享同一 vault 交替使用

## 场景标签

`知识库管理` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Hylo is a notes app with a Personal AI built in. You write; AI compiles your notes into context about you; your own 
> L32: - **Works for you.** Bots act on their own when notes arrive or on a schedule: compiling what you clip, updating yo

## 星数曲线

```mermaid
xychart-beta
    title "skoowoo/hylo 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-25"]
    y-axis "stars" 108 --> 115
    line [109, 111, 112, 113, 114, 114]
```

2026-11-26 109 → 2026-12-25 114（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c1e267ef0211` · [字段定义](../../DATASET.md)*
