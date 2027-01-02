# nano-step/nano-brain

⭐ 15 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nano-step/nano-brain) · 组织维护

**AI 编码代理的持久记忆与代码智能 MCP 服务器**

面向 AI 代理而非人类的 MCP 基础设施层，解决会话遗忘与代码库不可见两类问题：跨会话检索过往会话与决策，构建代码图谱并提供符号查找、调用链追踪、变更影响分析。提供 18 个 MCP 工具，混合检索基于 BM25 + pgvector 向量 + RRF + 时间衰减。自托管部署（Go 单二进制 + PostgreSQL），初始化向导自动配置 PostgreSQL 与嵌入服务并接入 MCP 客户端。需 PostgreSQL 且 pgvector ≥ 0.7.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个自描述 MCP 工具，覆盖记忆检索、代码导航与影响分析
- 混合检索：BM25 全文 + pgvector HNSW 向量 + RRF + 时间衰减
- 自动采集 OpenCode/Claude Code 会话并做 LLM 摘要式索引
- VPS 部署实现多机共享记忆，另提供 REST/OpenAPI 接口

## 适用场景

- 让编码代理在多台机器间共享项目记忆与决策记录
- 编辑前查询变更影响范围（谁调用/导入了该符号）
- 追踪 HTTP 路由的完整执行链并生成 Mermaid 图
- 跨会话检索过往错误、配置键与工单相关会话

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent-oriented memory and code intelligence over MCP. AI agents don't read docs — they call tools. nano-brain gives 
> L17: nano-brain is an infrastructure layer between your AI agent and your code. It solves two problems agents have:
> L22: Self-hosted (Go binary + PostgreSQL), works with any MCP client (Claude Code, OpenCode, Cursor, …), and returns str

## 星数曲线

```mermaid
xychart-beta
    title "nano-step/nano-brain 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-13", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `58dae209464e` · [字段定义](../../DATASET.md)*
