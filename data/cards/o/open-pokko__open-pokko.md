# open-pokko/open-pokko

⭐ 5 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/open-pokko/open-pokko) · [官网](https://open-pokko.github.io/website/) · 个人维护

**自托管的多 AI agent 团队：聊天、记忆、审批后执行**

自托管的 AI agent 群组应用：多个具名 agent（Pok）分工协作，可互相对话、辩论、投票，保留跨会话记忆与提醒，接入 60 种服务并支持自定义 MCP 服务器。工作流以图形方式串联触发、并行、分支、人工审批。带浏览器虚拟桌面与桌面应用两种执行环境，并可分别作为 Discord/Telegram/Slack/Teams 机器人运行。数据存于单个 SQLite 文件，API key 加密。MIT 许可，Node 24+，自称处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自托管多 agent 团队：辩论、投票、群聊、每日例会
- 工作流编排：并行/条件/等待/人工审批，支持定时与 webhook 触发
- 每个 agent 可拥有虚拟桌面（Pokko Burrow）并连接 60 种服务与 MCP
- 数据存于单个 SQLite 文件，支持 .pok 文件导出迁移

## 适用场景

- 在家庭服务器上运行一组 AI 助手处理日常任务与提醒
- 把例行工作（晨报、新闻监控）编排成带审批的自动化工作流
- 让 agent 通过 Discord/Telegram 机器人随时响应消息与审批请求

## 场景标签

`多智能体` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Poks** are AI agents you host yourself. Each one has a name, a face and a job. You ask the crew something, the ri
> L15: Bring your own model: any OpenAI-compatible provider, local or hosted. Add a second one and it takes over when the 

## 星数曲线

```mermaid
xychart-beta
    title "open-pokko/open-pokko 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-19 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b781bb29455e` · [字段定义](../../DATASET.md)*
