# PersonalClaw/PersonalClaw

⭐ 14 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PersonalClaw/PersonalClaw) · [官网](https://personalclaw.dev) · 个人维护

**自托管的个人 AI agent 平台：聊天、目标循环、记忆与知识库**

运行在自己电脑上的单用户个人 AI agent：提供多会话工具调用聊天、确定性监督下的自主目标循环、分层记忆、文档知识库（关键词检索始终可用，向量检索需绑定嵌入提供方）、SKILL.md 技能与应用商店、定时/钩子自动化，以及双向 MCP（可连接外部 MCP 服务器，也可对外暴露六个只读工具）。所有厂商能力均为可移除的应用，状态存于 ~/.personalclaw，核心功能可离线运行。v0.4.7 pre-1.0，声明可能有无迁移的破坏性更新。安装需 uv，模型可接本地 Ollama 或提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自主目标循环：目标分类、逐周期规划执行，可暂停/干预的确定性监督器
- 分层语义+情景+程序化记忆，支持从纠正中学习与 Obsidian 兼容笔记库
- 双向 MCP：连接外部 MCP 服务器，并对外暴露六个只读工具
- 权限门控应用平台：隔离→扫描→同意生命周期，执行点强制安全控制

## 适用场景

- 在本机运行一个可长期记忆、可执行定时任务的个人助手
- 让 agent 在监督下自主完成较长的目标任务
- 把个人文档建为知识库并在聊天中带引用检索
- 通过 MCP 把 agent 接入编辑器助手或外部工具服务器

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: A personal AI agent that runs on your own computer. It chats, remembers, works through longer goals and runs schedul
> L44: ### 🗣️ Agentic chat
> L128: |**MCP — both directions**|PersonalClaw **connects out to any MCP server** you configure in `~/.personalclaw/mcp.j

## 星数曲线

```mermaid
xychart-beta
    title "PersonalClaw/PersonalClaw 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-28", "2026-12-31"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-02 11 → 2026-12-31 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8c561b05ef02` · [字段定义](../../DATASET.md)*
