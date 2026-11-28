# tenuo-ai/tenuo

⭐ 110 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/tenuo-ai/tenuo) · [官网](https://tenuo.ai) · 组织维护

**为 AI agent 提供任务级加密授权，约束工具与参数**

Tenuo 是面向 AI agent 的授权库：以签名的 warrant（warrant 列明允许调用的工具、参数约束与有效期）承载权限，在动作执行前校验调用是否越界。支持跨框架、跨组织与离线（air-gapped）验证，委派生成的子 warrant 只能收窄父级权限（Subtractive Delegation）。提供 Python/TypeScript/Rust SDK，可嵌入 agent 运行时、MCP 工具服务器、API 网关或 Kubernetes 边界实施；核心与 sidecar 为 Apache-2.0 自托管，另提供可选的 Tenuo Cloud 托管控制面。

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

- 签名 warrant 携带工具白名单、参数约束与有效期，动作执行前拦截越界调用
- 委派链条单调收窄，每跳不可扩大父级权限
- 离线本地验证，无需中心授权服务，检查在 50μs 内完成
- 支持 Python/TypeScript/Rust，可接入 LangChain、MCP、FastAPI、Temporal 等边界

## 适用场景

- 限制多 agent 系统中每个 agent 只能调用其任务所需工具
- 在 MCP 工具服务器或 API 网关处对 agent 调用做统一鉴权
- 跨组织委派任务时给对方发放受限权限并独立验证
- 为敏感操作要求签名的人工审批凭证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Task-scoped authorization for AI agents.
> L117: |**Inside the agent runtime**|You own the application and want the shortest path to enforcement|Python functions, 
> L272: Tenuo is capability-based authorization. A warrant is a capability: a signed grant that lists the tools an agent m

## 星数曲线

```mermaid
xychart-beta
    title "tenuo-ai/tenuo 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28"]
    y-axis "stars" 101 --> 111
    line [102, 103, 104, 102, 105, 106, 107, 108, 109, 110, 110]
```

2026-10-26 102 → 2026-11-28 110（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e8f8b8eb56c2` · [字段定义](../../DATASET.md)*
