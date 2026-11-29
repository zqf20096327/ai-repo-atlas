# tenuo-ai/tenuo

⭐ 110 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/tenuo-ai/tenuo) · [官网](https://tenuo.ai) · 组织维护

**面向 AI agent 的任务级授权库：加密凭据约束工具调用**

Tenuo 提供 capability-based 的授权机制：签发的 warrant（warrant 含允许的工具、参数约束与过期时间）随请求传递，在工具执行前校验，委托只能缩小父级权限（Subtractive Delegation），支持离线验证与持有者绑定签名。提供 Python/TypeScript/Rust SDK、Docker 镜像与 Helm chart，可嵌入 agent 运行时、MCP 服务器、API 边界或 Kubernetes。核心自托管部分为 Apache-2.0；另有可选的托管控制面 Tenuo Cloud。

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

- warrant 为签名凭据，列出可用工具、参数约束与过期时间，执行前校验
- 委托单调递减：子 warrant 不能超出父级（Subtractive Delegation）
- 离线验证：无需联网查询，检查在 50 μs 内完成
- 提供 Python/TypeScript/Rust SDK 与 authorizer sidecar、Helm chart

## 适用场景

- 多 agent 系统中限制每个 agent 只能调用其任务所需的工具
- 在 MCP 工具服务器或 API 网关处强制执行授权边界
- 跨语言、跨组织的 agent 委托链上验证权限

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
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-29"]
    y-axis "stars" 101 --> 111
    line [102, 103, 104, 102, 105, 106, 107, 108, 109, 110, 110]
```

2026-10-27 102 → 2026-11-29 110（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e0c64f17e0ef` · [字段定义](../../DATASET.md)*
