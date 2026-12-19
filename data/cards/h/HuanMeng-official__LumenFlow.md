# HuanMeng-official/LumenFlow

⭐ 28 · Dart · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HuanMeng-official/LumenFlow) · 个人维护 · 中文 README

**本地优先的多平台 AI 聊天与角色扮演客户端**

用 Flutter 构建的本地优先 AI 聊天与角色扮演客户端，接入 13 个 AI 平台与 4 种协议，支持任意 OpenAI 兼容端点。内置 Agent 工具循环（工具调用、联网搜索/抓取、技能导入、MCP 服务器），提供滚动摘要与全局记忆机制、角色卡与世界书系统及内置 Character Card Studio。数据存于本地 SQLite，API 密钥经操作系统安全存储加密，支持多格式导出与全量备份。需从源码构建，覆盖 Android/iOS/Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 13 个 AI 平台与 4 种协议，支持任意 OpenAI 兼容端点
- Agent 工具循环：内置工具、联网搜索/抓取、SKILL.md 技能与 MCP 服务器
- 长对话记忆：滚动摘要、主动笔记、跨会话全局记忆
- 角色卡与世界书系统，内置 Character Card Studio

## 适用场景

- 在手机或桌面端统一管理多个 AI 平台的对话
- 导入角色卡进行带世界书与成长阶段的角色扮演
- 用本地存储与加密备份管理聊天记录和密钥
- 通过 MCP 服务器和技能包扩展模型工具能力

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A local-first AI chat & role-play client, built with Flutter.**
> L15: - **13 AI platforms, 4 protocols** – OpenAI, Claude, Gemini, DeepSeek, Kimi, MiniMax, Zhipu, SiliconFlow, Xiaomi Mi

## 星数曲线

```mermaid
xychart-beta
    title "HuanMeng-official/LumenFlow 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b762f2522697` · [字段定义](../../DATASET.md)*
