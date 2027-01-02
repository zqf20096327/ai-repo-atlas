# chetto1983/Aura

⭐ 37 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chetto1983/Aura) · [官网](https://piermarsync.it/) · 个人维护

**自托管办公 AI 助手：管邮件、文档、CRM 并可溯源记忆**

用 Go 编写的多用户自托管 AI 助手，单个二进制包含 agent、工具、CLI、Telegram 通道与内嵌 Web 应用。功能覆盖邮件/日历/联系人聚合（Gmail、Microsoft 365、IMAP/JMAP）、文档索引与带出处引用的问答、ArcadeDB 图记忆（含来源与有效期）、团队 CRM 与看板、定时任务、语音模式、图片视频生成（经 OpenRouter 计费）。不可逆操作（发送、永久删除）需确认卡片批准。以 Docker Compose appliance 分发，MIT 许可。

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

- ArcadeDB 图记忆：事实带来源与有效期，可浏览、可口头纠正
- 每身份独立沙箱（无宿主挂载、无 Docker socket）+ 能力授权与审计视图
- 模型路由可热切换：OpenRouter、ChatGPT 计划、内置 llama.cpp 服务器或 Ollama
- 延迟工具加载（tool_search）+ MCP 服务器按身份接入

## 适用场景

- 让 AI 助手代为整理邮件、起草回复并提醒重要事项
- 上传合同与报价单，问答时引用具体文件段落
- 对话中自动维护团队 CRM 与任务看板
- 在自有机器上运行多用户助手并保持本地数据控制权

## 场景标签

`AI 助手` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI assistant for office work, written in Go.**
> L24: Aura is a multi-user AI assistant you host yourself. One Go binary holds the agent,

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 34 --> 39
    line [36, 37, 35, 36, 37, 38, 37, 37]
```

2026-12-04 36 → 2027-01-02 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3df8f657407c` · [字段定义](../../DATASET.md)*
