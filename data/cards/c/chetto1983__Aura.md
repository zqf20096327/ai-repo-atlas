# chetto1983/Aura

⭐ 37 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/chetto1983/Aura) · [官网](https://chetto1983.github.io/Aura/) · 个人维护

**自托管办公 AI 助手：读邮件、管文档、带图记忆与定时任务**

用 Go 编写的多用户自托管 AI 助手，单个二进制包含 agent、工具、CLI、Telegram 通道与 Web 应用（cockpit）。功能覆盖邮件/日历/联系人聚合（Gmail、Microsoft 365、IMAP/JMAP）、带来源引用的文档索引、ArcadeDB 图记忆、CRM 与看板更新、办公室文件与媒体编辑、语音模式与 Telegram/WhatsApp 通道。不可逆操作（发送、永久删除）需确认卡片批准。以 Docker Compose appliance 分发，默认 OpenRouter 路由，也可用本地 llama.cpp 或 Ollama。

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

- ArcadeDB 图记忆：事实带来源与有效期，可浏览、可口头更正
- 延迟工具加载（tool_search）保持工具清单精简，MCP 服务器按身份挂载
- 每身份独立沙箱：无宿主挂载、无 Docker socket、有出网底线
- 发送/永久删除前强制确认卡片，支持中途停止并说明后果

## 适用场景

- 自托管一个能读邮件、起草回复并定时提醒的办公助手
- 让文档问答给出文件与段落出处的引用
- 团队用 CRM 和看板并由助手在对话中更新
- 本地模型部署，数据不出机器

## 场景标签

`AI 助手` `Agent 记忆` `文档问答` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI assistant for office work, written in Go.**
> L24: Aura is a multi-user AI assistant you host yourself. One Go binary holds the agent,
> L30: You pick the model in the web app's settings: OpenRouter (the default), a ChatGPT

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 34 --> 39
    line [36, 37, 35, 36, 37, 38, 37]
```

2026-11-28 36 → 2026-12-27 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2389de3314ce` · [字段定义](../../DATASET.md)*
