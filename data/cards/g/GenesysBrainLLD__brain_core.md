# GenesysBrainLLD/brain_core

⭐ 81 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/GenesysBrainLLD/brain_core) · 组织维护

**为 AI 代理和企业应用提供私有、可脱敏的共享记忆基础设施**

GenesysBrain 为智能体和用户提供记忆能力。写入方将文本发送到项目的 Space 中；masker 服务首先读取文本，隐藏每个名字和个人数值并替换为标签；核心从脱敏后的文本构建段落（供搜索）、模型基于段落编写的答案以及文本所陈述的类型化记录。智能体通过类型化写入和变更流共享记忆；聊天记录使其成为对话，模型会记住说话者的内容。可通过 CLI `gb`、TypeScript 和 Python SDKs 以及两个 MCP 服务器使用；运行在 Postgres 与 pgvector 上，并支持 OpenID Connect 进行身份验证。商业使用需要付费许可证。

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

- 智能体间的共享记忆，具备细粒度访问控制和可追溯来源
- 内置脱敏工具在文本摄入时自动隐藏个人数据
- 接入方式包括 CLI (`gb`)、TypeScript 和 Python SDKs，以及两个 MCP 服务器
- 运行在 Postgres 与 pgvector 上，并支持 OpenID Connect 身份验证

## 适用场景

- 为多个智能体提供共享的项目记忆
- 在企业场景下智能体记忆需脱敏和访问控制
- 通过类型化记录和变更流追踪知识来源

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: GenesysBrain keeps a memory for agents and people. A writer sends a text into a Space of a project: a service of it
> L15: and a feed of changes; the chat makes it a conversation whose model remembers what its speaker said. It is used fro
> L16: TypeScript and Python SDKs and two MCP servers, and runs on Postgres with pgvector, with OpenID Connect for identit

## 星数曲线

```mermaid
xychart-beta
    title "GenesysBrainLLD/brain_core 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 48 --> 84
    line [51, 71, 81]
```

2026-12-21 51 → 2026-12-26 81（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `badd989bc128` · [字段定义](../../DATASET.md)*
