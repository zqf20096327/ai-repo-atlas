# markhuangai/dense-mem

⭐ 42 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/markhuangai/dense-mem) · [官网](https://markhuang.ai/blog/ai-memory-beyond-rag) · 个人维护 · 中文 README

**自托管 MCP 记忆服务器：为 AI 客户端提供带证据溯源的记忆存取**

以 Go 编写的独立 HTTP MCP 服务器（Streamable HTTP）：AI 客户端提交 Evidence，服务器保留来源、修订与 append-only 生命周期，跨会话检索授权范围内的记忆，并提供 Recall/Trace 工作流、类型化声明与冲突/撤回谱系。存储以 PostgreSQL + pgvector 为持久层；单实例可用进程内存协调，多实例部署需 Redis 或等价分布式协调。提供托管演示、控制门户/用户门户、OAuth 登录接入及 Grafana 等部署示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 协议服务器（Streamable HTTP 与 stdio 代理），接入 Claude Desktop 等客户端
- Evidence 溯源机制：保留出现位置、来源修订与 append-only 生命周期
- 私有/团队共享记忆的显式权限控制
- PostgreSQL + pgvector 持久化；多实例部署需 Redis 协调

## 适用场景

- 为团队部署跨会话共享且带权限的 AI 助手记忆库
- 需要记忆可追溯、可撤回的合规场景
- 在自建基础设施内运行记忆服务以控制数据外流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Dense-Mem is a standalone HTTP MCP memory server using Streamable HTTP. AI
> L25: PostgreSQL with pgvector is the durable authority. Redis is coordination only:
> L93:  the MCP connection details. The local MCP endpoint is `http://127.0.0.1:8080/mcp`.

## 星数曲线

```mermaid
xychart-beta
    title "markhuangai/dense-mem 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-11-30", "2026-12-09", "2026-12-11"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-12 39 → 2026-12-11 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8838b53c6e77` · [字段定义](../../DATASET.md)*
