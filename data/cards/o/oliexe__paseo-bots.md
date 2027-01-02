# oliexe/paseo-bots

⭐ 113 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/oliexe/paseo-bots) · [官网](https://www.npmjs.com/package/@oliexe/paseo-bots) · 个人维护

**Paseo 的个人 AI 机器人插件：可聊天、定时运行和组队**

面向 Paseo 应用的插件，在 Paseo 内提供多个个人 AI 机器人：每个机器人可配置指令、模型、记忆、技能与工具，支持在 Bots 界面聊天或按计划（cron、间隔、webhook）运行例程。机器人可组成团队，由 Chief of Staff 分派任务；技能与 MCP 服务器可从 GitHub、Claude Code、Claude Desktop 或 Cursor 导入；连接应用经 Composio 接入 Gmail、Slack、Notion 等。安装需宿主机 Paseo 0.18.0 及以上并已配置 agent provider。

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

- 每个机器人具备持久记忆（MEMORY.md 与每日日志）
- 支持 cron、间隔、一次性与本地 webhook 的例程调度
- 团队协作：Chief of Staff 将请求分派给其他机器人
- 从 Claude Code / Claude Desktop / Cursor 导入 MCP 服务器

## 适用场景

- 让机器人定时执行简报或提醒任务
- 为邮件分拣、调研等角色创建预设机器人
- 把机器人组队协作处理复杂请求

## 场景标签

`聊天机器人` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Personal bots for Paseo. Give each bot instructions, a model, memory, skills and tools, then chat with it in Bots or
> L15: |**Skills & Tools**|One library of skills and MCP servers, switched on per bot. Import skills from GitHub and MCP s

## 星数曲线

```mermaid
xychart-beta
    title "oliexe/paseo-bots 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 74 --> 116
    line [77, 78, 80, 82, 85, 89, 94, 97, 99, 101, 102, 104, 105, 107, 109, 110, 111, 113, 113]
```

2026-12-04 77 → 2027-01-02 113（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cd4e531d01f0` · [字段定义](../../DATASET.md)*
