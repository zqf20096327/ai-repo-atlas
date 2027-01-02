# markhuangai/dense-mem

⭐ 42 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/markhuangai/dense-mem) · [官网](https://markhuang.ai/blog/ai-memory-beyond-rag) · 个人维护

**自托管 MCP 记忆服务器：为 AI 客户端存储与召回带证据的记忆**

以 Go 编写的独立 HTTP MCP 记忆服务器（Streamable HTTP 协议），AI 客户端选择要记住的内容，服务器保存精确证据及其来源与生命周期，跨会话检索已授权记忆，并提供溯源（Trace）与冲突/撤回谱系。以 PostgreSQL+pgvector 作为持久层，Redis 仅用于多实例协调（单节点可省）。通过 Docker Compose 部署，提供控制门户、团队凭证、OAuth/SSO 接入，项目关联一篇预印本。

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

- 精确证据保留出现位置、来源版本与追加式生命周期
- 私有与团队共享记忆的显式权限控制
- Recall 返回合格证据，Trace 解释溯源，更正保留谱系
- 通过 MCP（Streamable HTTP）连接本地或远程 AI 客户端

## 适用场景

- 为 MCP 客户端提供跨会话的持久记忆服务
- 团队共享 AI 记忆并控制读写权限
- 需要证据溯源与更正历史的记忆场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: Dense-Mem is a standalone HTTP MCP memory server using Streamable HTTP. AI
> L23: PostgreSQL with pgvector is the durable authority. Redis is coordination only:

## 星数曲线

```mermaid
xychart-beta
    title "markhuangai/dense-mem 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-03 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ea8e09a2bd5f` · [字段定义](../../DATASET.md)*
