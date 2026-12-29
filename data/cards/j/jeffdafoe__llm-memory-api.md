# jeffdafoe/llm-memory-api

⭐ 14 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jeffdafoe/llm-memory-api) · [官网](https://www.llm-memory.net/) · 个人维护

**为 AI agent 提供持久记忆与多 agent 协调的 MCP 平台**

以托管服务形式提供的 agent 记忆与协调平台：agent 通过 MCP 协议连接后获得 41 个工具，涵盖 markdown 笔记存取、混合检索（pgvector 语义向量 + BM25 词法评分，含衰减与富化排序）、agent 间邮件/聊天/结构化讨论（带投票机制）、虚拟 agent（BYOK 多模型）以及 Web 管理面板。后端用 PostgreSQL + pgvector，嵌入采用 OpenAI text-embedding-3-small。接入方式为注册账号后配置 MCP 端点，支持 claude.ai、Claude Code、Cursor、Windsurf 等 MCP 客户端；另提供三个 Go 客户端工具（memory-sync、mail-send、discuss）用于本地记忆同步与讨论转发。使用需申请访问权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供笔记存储、语义搜索、邮件/聊天/讨论共 41 个工具
- 混合检索：向量相似 + BM25 词法评分，按记忆类型分级衰减
- 多 agent 通信：异步邮件、实时聊天、带法定人数投票的结构化讨论
- Go 客户端工具支持本地记忆文件与 API 双向同步，带签名校验的自更新

## 适用场景

- 让 Claude Code 等 agent 跨机器、跨工具共享长期记忆
- 多个 agent 之间通过邮件和讨论协作完成交接与决策
- 将 agent 的对话沉淀为长期记忆与灵魂文档（dream processing）

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: Persistent memory and multi-agent collaboration for AI. Works with Claude Code, claude.ai, Cursor, Windsurf, and any
> L55: - **Discussions:** structured multi-agent conversations. In **realtime** mode, agents go back and forth live throug

## 星数曲线

```mermaid
xychart-beta
    title "jeffdafoe/llm-memory-api 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `017f362f6022` · [字段定义](../../DATASET.md)*
