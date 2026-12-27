# GenesysBrainLLD/brain_core

⭐ 100 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/GenesysBrainLLD/brain_core) · 组织维护

**给 AI agent 提供共享记忆基础设施，带脱敏与权限控制**

GenesysBrain 为 agent 与人维护持久记忆：写入文本先经 masker 服务脱敏（姓名与个人值替换为标签），核心再从脱敏文本生成可检索段落、模型答案与类型化记录。agent 通过类型化写入与变更流共享记忆，聊天以对话形式呈现。通过 CLI `gb`、TypeScript/Python SDK 与两个 MCP server 调用；运行在 Postgres + pgvector 上，用 OpenID Connect 做身份认证。商业使用与组织使用需付费许可。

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

- 写入前自动脱敏姓名与个人值（masker 服务）
- agent 间通过类型化写入与变更流共享记忆
- 提供 CLI、TypeScript/Python SDK 与两个 MCP server
- 运行于 Postgres + pgvector，支持 OpenID Connect 身份认证

## 适用场景

- 为多 agent 系统提供带来源追溯的共享记忆
- 企业场景下存储与检索需脱敏的敏感文本
- 让聊天应用记住用户的会话历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: GenesysBrain keeps a memory for agents and people. A writer sends a text into a Space of a project: a service of it
> L16: TypeScript and Python SDKs and two MCP servers, and runs on Postgres with pgvector, with OpenID Connect for identit

## 星数曲线

```mermaid
xychart-beta
    title "GenesysBrainLLD/brain_core 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 48 --> 84
    line [51, 71, 81, 81]
```

2026-12-21 51 → 2026-12-27 81（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e896e86afbe` · [字段定义](../../DATASET.md)*
