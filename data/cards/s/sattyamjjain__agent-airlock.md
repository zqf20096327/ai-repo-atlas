# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**为 AI agent 工具调用做前置校验的安全层**

以 Python 装饰器形式提供的进程内工具调用契约层：在工具执行前运行固定检查序列——Pydantic V2 严格模式参数校验、剔除签名外的幽灵参数、基于 fix_hints 的自愈重试、RBAC/速率/成本预算授权、文件路径与网络出口校验、PII 与密钥脱敏及审计日志；被拦截调用返回结构化拒绝而非异常，供模型据此重试。提供 23 个适配模块覆盖 19 个框架，也可置于 Claude Code、Codex 等编码 agent 与 MCP 服务器前。面向构建 AI agent 应用的 Python 开发者。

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

- 一个装饰器实现严格参数校验、幽灵参数剥离与自愈重试提示
- 覆盖路径、URL、shell 与安装器参数的调用前检查及按 CVE 的 MCP 防护
- 23 个适配模块支持 LangChain、LangGraph、OpenAI Agents SDK、Anthropic 等框架
- 提供人工审批升级、一次性效果守卫与 JSON-Lines 审计日志

## 适用场景

- 防止 LLM 传错类型或编造参数导致工具行为异常
- 为 MCP 服务器加固 shell 注入与 SSRF 等 CVE 攻击面
- 对不可逆操作接入审批后再放行
- 在 agent 框架中统一接入工具调用安全策略

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L63: The decorator runs a fixed sequence of gates before your function and sanitises after it.
> L199: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-28"]
    y-axis "stars" 18 --> 28
    line [19, 20, 21, 23, 24, 25, 27, 27]
```

2026-11-29 19 → 2026-12-28 27（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6e93b5270285` · [字段定义](../../DATASET.md)*
