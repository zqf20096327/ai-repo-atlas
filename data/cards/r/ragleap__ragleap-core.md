# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：先请示后行动的企业角色智能体**

MIT 许可的自托管平台核心引擎，提供 50 个按角色划分的 AI 员工（9 个通用角色、37 个垂直角色、引用来源的研究员及三角色评审面板），从自有文档回答问题并在审批门控下执行发邮件、更新 CRM、建日历事件、运行沙箱工具等动作，支持 off/semi/full 三档自主模式。附 /office 仪表盘管理审批、任务与审计日志。脚本一键安装依赖 Docker；含 RAG、记忆、安全、语音、运维等 Python/Java/npm 子包，Ollama 可全本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 50 个角色化 AI 员工与三档自主模式（默认 off）
- 审批门控动作执行：邮件/Slack/webhook/CRM/日历/沙箱工具
- Graph RAG（Neo4j 知识图谱检索）与 outcome-weighted 记忆
- 可全本地运行（Ollama 对话与嵌入）或接 20 家具名供应商

## 适用场景

- 在自有服务器上部署基于内部文档回答并代执行操作的 AI 员工
- 给敏感业务动作加人工审批门控
- 用 MCP 客户端白名单接入远程工具
- 本地无 API key 环境跑通完整问答流程

## 场景标签

`RAG` `文档问答` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L65: **50 role-based AI Employees:** 9 core generalist roles (AI Manager, Secretary, CEO, Sales, Support, HR, Finance, M
> L73: - Safe tools, all opt-in: Python and shell in a network-less sandbox, read-only page fetch, an MCP client with an a

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 23 --> 34
    line [24, 25, 26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-23 24 → 2026-12-22 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `44dce74d81c4` · [字段定义](../../DATASET.md)*
