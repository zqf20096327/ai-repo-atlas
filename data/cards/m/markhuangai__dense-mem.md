# markhuangai/dense-mem

⭐ 41 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/markhuangai/dense-mem) · [官网](https://markhuang.ai/blog/ai-memory-beyond-rag) · 个人维护

**自托管 MCP 记忆服务器：为 AI 客户端保存带出处的长期记忆**

用 Go 编写的独立 HTTP MCP 记忆服务器（Streamable HTTP）：AI 客户端提交 Evidence，服务器保留其来源与生命周期，跨会话检索授权记忆，提供 Recall 与 Trace 等操作。以 PostgreSQL+pgvector 为持久存储，多实例部署需 Redis 做协调；单实例可用进程内存。通过 Docker Compose 部署，提供控制门户与用户门户创建团队和凭证，嵌入模型默认用 OpenAI，可换其他 provider。附托管演示站点与预印论文。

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

- Evidence 保留出现位置、来源版本与 append-only 生命周期
- 私有与团队共享记忆有显式目标，共享可见不等于可修改
- Recall 返回合格 Evidence，Trace 解释其来源与谱系
- Docker Compose 一键部署，镜像发布于 GHCR

## 适用场景

- 为接入 MCP 的 AI 客户端提供跨会话记忆
- 团队内共享有权限控制的记忆库
- 需要记忆带来源与修正谱系的合规场景
- 先试用托管演示再决定自托管

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: Dense-Mem is a standalone HTTP MCP memory server using Streamable HTTP. AI
> L25: PostgreSQL with pgvector is the durable authority. Redis is coordination only:

## 星数曲线

```mermaid
xychart-beta
    title "markhuangai/dense-mem 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-19", "2026-11-30", "2026-12-03"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-10-31 39 → 2026-12-03 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5870180ae828` · [字段定义](../../DATASET.md)*
