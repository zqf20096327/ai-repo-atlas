# markhuangai/dense-mem

⭐ 42 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/markhuangai/dense-mem) · [官网](https://markhuang.ai/blog/ai-memory-beyond-rag) · 个人维护 · 中文 README

**自托管 MCP 记忆服务器：为 AI 客户端提供带证据溯源的记忆存取**

以 Go 编写、以 Docker 部署的独立 HTTP MCP 记忆服务器（Streamable HTTP）。AI 客户端选择要记忆的内容，服务器保存精确 Evidence 及其来源与生命周期，支持类型化声明、冲突检测、嵌入与召回，跨会话检索已授权记忆。PostgreSQL + pgvector 作为持久存储，单节点可用进程内存协调，多实例部署需 Redis。提供托管演示、控制门户、OAuth/SSO 接入及 Python/ADK/LangChain 集成文档。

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

- MCP 服务器（Streamable HTTP），跨会话检索授权记忆
- Evidence 保留出现位置、来源版本、溯源与 append-only 生命周期
- PostgreSQL + pgvector 持久化，私有/团队共享记忆的显式权限控制
- Trace 解释证据来源，更正与撤回保留谱系

## 适用场景

- 为团队 AI 客户端搭建自托管长期记忆服务
- 需要记忆可溯源与审计的企业 AI 部署
- 多实例部署下共享记忆并控制访问权限

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Dense-Mem is a standalone HTTP MCP memory server using Streamable HTTP. AI
> L25: PostgreSQL with pgvector is the durable authority. Redis is coordination only:

## 星数曲线

```mermaid
xychart-beta
    title "markhuangai/dense-mem 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-09", "2026-12-22"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-23 40 → 2026-12-22 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a7545cb36238` · [字段定义](../../DATASET.md)*
