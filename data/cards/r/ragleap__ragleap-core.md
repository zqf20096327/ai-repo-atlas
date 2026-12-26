# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：先经人工批准再执行动作**

RagLeap Core 是自托管 AI 员工平台 RagLeap 的开源引擎（MIT），AI 员工从用户自有服务器上的文档回答问题，发送邮件/Slack/webhook、更新 HubSpot、创建 Google Calendar 事件等动作默认经批准门控。提供 50 个角色化 AI 员工（9 个通用角色加 37 个垂直角色）、三角色评审面板、结果加权记忆、沙箱工具、Neo4j Graph RAG 与 M 个 Python/Java/npm 子包。可用 Ollama 完全本地运行，或接入 21 个命名 provider。Windows 安装器仅在两台机器上验证过，macOS/Linux 桌面未验证。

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

- 50 个角色化 AI 员工，含三角色评审面板（Critic/Judge/Panel Chair）
- 审批门控的动作执行与三种自治模式（off/semi/full）
- 网络隔离沙箱中的 Python/shell 工具与带白名单的 MCP 客户端
- Neo4j 图谱检索与可插拔向量后端（Chroma/LanceDB/Redis/Upstash/OpenSearch）

## 适用场景

- 在自己服务器上部署基于自有文档回答的 AI 员工
- 让 AI 在发送邮件、更新 CRM 等动作前经过人工批准
- 用 Ollama 在本地无 API key 环境运行完整平台

## 场景标签

`工作流自动化` `RAG` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 
> L100: > **Open source, self-hosted.** `ragleap-core` (this repo) is MIT-licensed, completely free, and never requires a 

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 25 --> 34
    line [26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-27 26 → 2026-12-26 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `411a6ce5d1c9` · [字段定义](../../DATASET.md)*
