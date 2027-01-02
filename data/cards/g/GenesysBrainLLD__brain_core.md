# GenesysBrainLLD/brain_core

⭐ 115 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/GenesysBrainLLD/brain_core) · 组织维护

**给 AI agent 提供共享记忆基础设施，含脱敏与访问控制**

GenesysBrain 为 agent 与人提供持久记忆：写入文本先经 masker 服务隐藏人名与个人值，再由核心构建可检索片段、模型生成的回答与类型化记录；agent 通过类型化写入与变更流共享记忆。使用入口包括 CLI gb、TypeScript/Python SDK 与两个 MCP server，运行于 Postgres+pgvector，身份用 OpenID Connect。商业使用及组织使用需付费许可，客户端软件与 30 天评估除外。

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

- 写入前自动数据脱敏（masker 隐藏姓名与个人值）
- 跨 agent 共享记忆：类型化写入与变更流
- CLI、TypeScript/Python SDK 与两个 MCP server 多种接入方式
- 运行于 Postgres+pgvector，OpenID Connect 身份认证

## 适用场景

- 多 agent 系统间共享知识并保持来源可追溯
- 企业场景下对记忆内容做数据脱敏与访问控制
- 为聊天应用提供跨会话记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: GenesysBrain keeps a memory for agents and people. A writer sends a text into a Space of a project: a service of it
> L16: TypeScript and Python SDKs and two MCP servers, and runs on Postgres with pgvector, with OpenID Connect for identit

## 星数曲线

```mermaid
xychart-beta
    title "GenesysBrainLLD/brain_core 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 45 --> 123
    line [51, 71, 81, 100, 117, 116, 115, 115]
```

2026-12-21 51 → 2027-01-02 115（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bc0b2f813a71` · [字段定义](../../DATASET.md)*
