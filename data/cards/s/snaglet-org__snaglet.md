# snaglet-org/snaglet

⭐ 4 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/snaglet-org/snaglet) · 组织维护

**本地优先的桌面工作区：与 AI agent 共享文档、表格与线程**

免费的 macOS 桌面应用，将文档、线程、日历、自设计表格与 agent 记忆存放在本地 Postgres 数据库中，并可关联磁盘上的项目文件夹。agent 通过本地 embeddings 模型按关键词和语义检索工作区内容；支持单 agent 或多 agent 互提及对话、定时唤醒、TypeScript hooks、prompt 缓存，并可同时作为 MCP 客户端与服务器。模型可接入托管服务或经 Ollama/LM Studio 使用本地模型。需 macOS 14+ Apple Silicon，自带数据库，提供 .dmg 安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Postgres 存储，全部数据集中在 ~/.snaglet 单一目录
- agent 可按关键词与语义检索文档、记录、记忆与消息（本地 embeddings 模型）
- 支持多 agent 对话、定时唤醒、hooks 与 prompt 缓存
- MCP 双向支持：agent 调用 MCP 服务器，外部 MCP 客户端可访问工作区

## 适用场景

- 在同一工作区管理项目计划、对话与 agent 记忆
- 让多个 agent 协作处理文档与表格数据
- 通过 Ollama 或 LM Studio 用本地模型运行 agent
- 定时自动化任务与工作区内容检索

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Snaglet is a free desktop app where docs, threads, summaries, projects and database tables live together in a local 
> L18: |Threads and home threads|Threads|Talk with one agent or several; agents mention each other|
> L23: |Agents|Agents|Roles, instructions and models you choose per agent|

## 星数曲线

```mermaid
xychart-beta
    title "snaglet-org/snaglet 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `caba906a06b1` · [字段定义](../../DATASET.md)*
