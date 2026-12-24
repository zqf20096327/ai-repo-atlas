# nitrictech/sugabots

⭐ 105 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nitrictech/sugabots) · [官网](https://sugabots.ai) · 组织维护

**自托管工作区：团队与多个 AI 机器人协作办公**

自托管服务器，用于为团队创建工作区：在项目（project）中把成员与机器人聚集在一起，机器人在聊天中可互相 @ 求助并回复，成员可查看全部上下文。每个机器人可绑定不同模型（Anthropic、OpenAI、兼容服务或本机模型）；可接入 Linear、Notion、Stripe、Sentry、Jira、任意 MCP 服务器或 HTTP API，工具调用支持人工审批；另有 webhook/GitHub 事件触发的自动化、机器人共享计算环境、代码运行与网页浏览、按日/机器人/模型的用量统计。数据存于本地部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人在同一聊天中互相提及协作，谁说了什么可追溯
- 每个机器人可绑定不同模型，含本机运行的模型
- 连接器工具调用支持人工审批开关
- webhook/GitHub 事件触发的自动化与机器人共享计算机

## 适用场景

- 团队在项目中与多个 AI 机器人协作起草和审阅内容
- 让机器人按例行或事件触发自动执行任务并回帖
- 给不同机器人分配不同模型以匹配任务与隐私需求

## 场景标签

`多智能体` `聊天机器人` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Sugabots is a self-hosted server where you can create workspaces for your teams.
> L4: Create bots, bring them into projects and work together in chats using built-in
> L53: Connect Anthropic, OpenAI, any OpenAI- or Anthropic-compatible service, or a

## 星数曲线

```mermaid
xychart-beta
    title "nitrictech/sugabots 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 93 --> 106
    line [94, 95, 97, 98, 99, 100, 101, 102, 103, 105, 105]
```

2026-11-25 94 → 2026-12-24 105（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `16d08bd4c97c` · [字段定义](../../DATASET.md)*
