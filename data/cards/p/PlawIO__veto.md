# PlawIO/veto

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/PlawIO/veto) · [官网](https://veto.so) · 组织维护

**AI agent 工具调用的授权策略内核：拦截、放行或升级审批**

Veto 位于 agent 与其可执行工具之间，对工具名与参数做确定性策略评估，在 handler 运行前给出 allow/deny/warn/log/require_approval 决定，治理对象是工具调用而非 prompt。规则用 YAML 声明，支持用自然语言句子生成规则（本地路径无需 provider SDK 或 API key）；未命中规则时回退到内置策略包。提供 TypeScript 与 Python SDK、CLI、MCP 代理，以及面向十余个 agent 框架的适配器；决策可写为可离线验证的 receipt 链，支持 docker compose 自托管与 BYOC 部署，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对工具调用做确定性策略评估，动作含 block/allow/warn/log/require_approval
- 自然语言句子转 YAML 规则，纯本地路径无需 API key
- 覆盖 LangChain、OpenAI Agents、Claude SDK、MCP 等十余个运行时适配器
- 决策生成可离线验证的 veto.receipt/1 receipt 链

## 适用场景

- 给 agent 的 bash/文件/转账等敏感工具调用加拦截与审批门
- 团队用 YAML 规则统一管控 agent 可执行的操作范围
- 对敏感决策生成可审计、可离线验证的 receipt 记录

## 场景标签

 · 领域:LLM 基础设施/agent 安全与治理

## 证据(README 行号)

> L9: Veto sits between an agent and the tools it can execute. It evaluates tool name + arguments against deterministic po
> L34: Pass `safeTools` to LangChain, LangGraph, Vercel AI SDK, OpenAI Agents, MCP adapters, Claude SDK, Google ADK, Mastr

## 星数曲线

```mermaid
xychart-beta
    title "PlawIO/veto 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2ebae8c7aac0` · [字段定义](../../DATASET.md)*
