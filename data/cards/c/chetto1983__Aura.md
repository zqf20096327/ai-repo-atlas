# chetto1983/Aura

⭐ 37 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chetto1983/Aura) · [官网](https://chetto1983.github.io/Aura/) · 个人维护

**自托管办公 AI 助手：邮件/文档/CRM/任务记忆一体**

用 Go 编写的多用户自托管 AI 助手，单个二进制内含 agent、工具、CLI、Telegram 通道与 Web 应用。读取并起草邮件、从文档中带出处回答、维护 CRM 与看板、以 ArcadeDB 图存储带来源的记忆，定时任务与提醒通过 task 工具运行，不可逆操作前需确认。通过 Docker Compose 编排 Postgres、ArcadeDB 等组件，模型路由可选 OpenRouter（默认）、ChatGPT、内置 llama.cpp 服务器或 Ollama；本地模型时数据不出机器。目标用户为想在自己机器上运行办公助手的个人或团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ArcadeDB 图记忆：事实带来源与有效期，可浏览、可口头纠错
- 每身份独立沙箱：无宿主挂载与 Docker socket，文件经通道回传
- MCP 工具按需加载（tool_search），支持技能、插件与多 MCP 服务器
- 邮件/日历/文档/CRM/看板集成，不可逆操作需确认卡片

## 适用场景

- 在我自己的服务器上跑一个能读邮件、起草回复的办公助手
- 上传合同和报价单，让助手带文件出处回答问题
- 定时提醒和周期任务自动执行并回到原对话

## 场景标签

`AI 助手` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI assistant for office work, written in Go.**
> L24: Aura is a multi-user AI assistant you host yourself. One Go binary holds the agent,
> L31: plan, the bundled llama.cpp server, or Ollama. Keeping the data local does not keep a

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-29"]
    y-axis "stars" 34 --> 39
    line [36, 37, 35, 36, 37, 38, 37, 37]
```

2026-11-30 36 → 2026-12-29 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2d2d647a5672` · [字段定义](../../DATASET.md)*
