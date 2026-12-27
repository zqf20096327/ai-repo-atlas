# oliexe/paseo-bots

⭐ 109 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**给 Paseo 加个人 AI 机器人团队：指令、记忆、定时任务与协作**

Paseo 编辑器的一个插件，在其内部提供五个可定制的 bot：为每个 bot 配置指令、模型提供商、审批模式与头像；bot 维护 MEMORY.md 记忆与每日聊天日志，支持 cron/间隔/一次性/webhook 的定时例程，可组队由 Chief of Staff 分派请求。技能库支持从 GitHub 导入技能、从 Claude Code/Claude Desktop/Cursor 导入 MCP 服务器；通过 Composio 接入 Gmail、Slack 等 2,000+ 应用。需 Paseo 0.18.0+ 主机并已配置 agent 提供商，例程运行需主机 PATH 中有 paseo CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bot 独立的 MEMORY.md 记忆与每日聊天日志
- Cron/间隔/一次性/本地 webhook 四种例程调度与运行历史管理
- 团队模式：Chief of Staff 接收请求并分派给其他 bot
- /learn 将任务做法固化为可复用技能

## 适用场景

- 让 bot 定时执行简报、提醒或研究任务
- 给邮件分类、调研等角色创建专属 bot
- 把团队请求交给 Chief of Staff 统一分派

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L11: |**Bots**|Instructions, provider and model, host, approval mode and an avatar. Start blank or from a role such as E
> L40: Requires Paseo **0.18.0 or later** on the host and connected clients, with plugins enabled and an agent provider co

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 73 --> 112
    line [76, 77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105, 107, 109, 109]
```

2026-11-28 76 → 2026-12-27 109（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a6a6d56809bf` · [字段定义](../../DATASET.md)*
