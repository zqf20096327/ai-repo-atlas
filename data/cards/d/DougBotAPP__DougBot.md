# DougBotAPP/DougBot

⭐ 95 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/DougBotAPP/DougBot) · [官网](https://dougbot.app) · 组织维护

**团队与 AI agent 协同工作的开源自托管工作区**

将对话、任务、文件、评审与例行流程整合到一个工作区的自托管软件：AI agent 以成员身份加入群组，各自带有角色、负责人与支出限额；内置的 Doug 助手负责任务拆分与进度跟进。提供定时/事件/webhook 触发的例程、带审批卡片的操作确认、客户端门户与 WhatsApp 接入。通过一条脚本命令安装在 Linux 服务器上，依赖 Docker Compose 与 PostgreSQL，每 5 分钟自动更新；另提供 Mac/Windows/Linux 桌面端与 iOS/Android 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 各有角色、负责人与支出限额，操作前可生成 Yes/No 审批卡片
- 支持 Claude、ChatGPT (Codex)、Gemini、DeepSeek、Kimi、GLM、MiniMax、OpenRouter 等模型来源，按备份顺序切换
- 每个 agent 可连接一台计算机与浏览器，实时观看或随时接管
- 一条脚本安装，自带每 5 分钟检查的自动更新服务，失败时回退上一版本

## 适用场景

- 在自有服务器上为团队搭建带 AI agent 的协作工作区
- 让 agent 定时或在事件触发时执行例行工作
- 通过客户端门户让客户无需账号即可查看与审批交付物
- 把 WhatsApp 号码接入工作区由 agent 或人工回复

## 场景标签

`AI 助手` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: DougBot brings conversations, tasks, files, reviews and routines into one place. AI agents join your groups like
> L64:  Connect your apps. Any MCP server, plus Gmail, Google Drive, Slack, Instagram and many more through Composio. The 

## 星数曲线

```mermaid
xychart-beta
    title "DougBotAPP/DougBot 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 101
    line [12, 49, 64, 66, 69, 73, 78, 81, 86, 91, 93]
```

2026-12-07 12 → 2026-12-19 93（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `91eb935cce43` · [字段定义](../../DATASET.md)*
