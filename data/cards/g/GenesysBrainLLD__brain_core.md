# GenesysBrainLLD/brain_core

⭐ 71 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/GenesysBrainLLD/brain_core) · 组织维护

**为 AI agent 与应用提供私有记忆基础设施与跨 agent 知识共享**

GenesysBrain 为 agent 和人维护共享记忆：写入方将文本送入项目 Space，内置 masker 服务先遮蔽姓名与个人值为标签，核心从遮蔽后文本构建可检索片段、模型据此生成的回答以及文本陈述的类型化记录；agent 通过类型化写入与变更流共享记忆，聊天功能提供记住说话者内容的会话。访问方式包括 CLI `gb`、TypeScript 与 Python SDK 及两个 MCP 服务器，运行依赖 Postgres 与 pgvector，身份用 OpenID Connect。Mac 本地安装用于个人评估，Linux+NVIDIA GPU 部署面向组织；安装需调用 OpenAI API 或兼容网关，无模型配置时以模拟模型演示流程但拒绝生成回答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- masker 服务在写入前遮蔽姓名与个人值
- 跨 agent 共享记忆：类型化写入与变更流
- 提供 CLI、TypeScript/Python SDK 与两个 MCP 服务器
- 运行于 Postgres+pgvector，使用 OpenID Connect 身份

## 适用场景

- 多 agent 系统间共享带访问控制的知识
- 企业内部需要来源可溯与数据脱敏的记忆存储
- 带记忆的对话应用开发

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9: GenesysBrain keeps a memory for agents and people. A writer sends a text into a Space of a project: a service of its
> L11: search finds, the answers a model writes from them, and the typed records the text states. Agents share that memory
> L13: TypeScript and Python SDKs and two MCP servers, and runs on Postgres with pgvector, with OpenID Connect for identit

## 星数曲线

```mermaid
xychart-beta
    title "GenesysBrainLLD/brain_core 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 49 --> 73
    line [51, 71, 71]
```

2026-12-21 51 → 2026-12-25 71（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c5ea13d3c61` · [字段定义](../../DATASET.md)*
