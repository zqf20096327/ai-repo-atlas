# GenesysBrainLLD/brain_core

⭐ 71 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/GenesysBrainLLD/brain_core) · 组织维护

**为 AI agent 提供带访问控制与脱敏的共享记忆基础设施**

GenesysBrain 为 agent 与人维护跨会话记忆：写入文本先经独立的 masker 服务隐藏姓名与个人值，再由核心生成可检索的段落、模型答案与类型化记录；agent 通过类型化写入与变更流共享记忆，聊天基于记忆进行对话。使用方式包括 CLI `gb`、TypeScript/Python SDK 与两个 MCP server，运行于 Postgres+pgvector，身份采用 OpenID Connect。个人评估可在 Mac 本地安装，组织部署需带 NVIDIA GPU 的 Linux 主机；安装需调用 OpenAI API 或兼容网关，无模型配置时以模拟回答演示流程并拒绝真实回答（answer_unavailable）。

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

- 写入前自动数据脱敏（masker 服务隐藏个人值）
- 类型化写入与变更流实现多 agent 共享记忆
- 提供 CLI、TypeScript/Python SDK 与两个 MCP server 接入
- 运行于 Postgres+pgvector，身份用 OpenID Connect

## 适用场景

- 为多 agent 系统搭建共享且可溯源的知识记忆
- 企业场景下对进入记忆的数据做个人值脱敏与细粒度授权
- 让聊天应用记住用户历史对话内容

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: GenesysBrain keeps a memory for agents and people. A writer sends a text into a Space of a project: a service of its
> L12: and a feed of changes; the chat makes it a conversation whose model remembers what its speaker said. It is used fro
> L13: TypeScript and Python SDKs and two MCP servers, and runs on Postgres with pgvector, with OpenID Connect for identit

## 星数曲线

```mermaid
xychart-beta
    title "GenesysBrainLLD/brain_core 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 49 --> 73
    line [51, 71]
```

2026-12-21 51 → 2026-12-24 71（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `899b1d63c908` · [字段定义](../../DATASET.md)*
