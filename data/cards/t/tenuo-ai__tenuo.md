# tenuo-ai/tenuo

⭐ 113 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/tenuo-ai/tenuo) · [官网](https://tenuo.ai) · 组织维护

**为 AI Agent 提供任务级加密授权：限定工具与参数范围**

以签名的 warrant（列明允许调用的工具、参数约束与过期时间的授权凭证）在工具执行点强制校验 Agent 的权限。授权可在服务与 Agent 交接间传递，且每次委托只能收窄父级权限；校验本地离线完成，无需中心授权服务，耗时低于 50μs。提供 Python/TypeScript/Rust SDK，可嵌入 Agent 运行时、MCP 工具服务器、API 网关、Kubernetes 等边界强制执行，另可选用 Tenuo Cloud 托管控制面。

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

- warrant 凭证限定可用工具、参数约束与过期时间，执行前拦截越权调用
- 委托链条单调收窄（Subtractive Delegation），无法扩大父级权限
- holder-bound 设计：凭证绑定公钥签名，复制凭证无法使用
- 本地离线验证，无需网络与中心授权服务

## 适用场景

- 多 Agent 系统中跨服务传递任务权限并防止越权
- 在 MCP 工具服务器或 API 网关处校验 Agent 调用
- 为敏感操作要求签名的人工审批
- 离线/隔离环境下的本地授权校验

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Task-scoped authorization for AI agents.
> L117: |**Inside the agent runtime**|You own the application and want the shortest path to enforcement|Python functions, 
> L272: Tenuo is capability-based authorization. A warrant is a capability: a signed grant that lists the tools an agent m

## 星数曲线

```mermaid
xychart-beta
    title "tenuo-ai/tenuo 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 101 --> 114
    line [102, 105, 106, 107, 108, 109, 110, 111, 113, 113]
```

2026-11-07 102 → 2026-12-07 113（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b1ff7e7907e4` · [字段定义](../../DATASET.md)*
