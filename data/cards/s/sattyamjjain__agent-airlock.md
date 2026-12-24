# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**AI agent 工具调用的进程内校验防护层**

以单个 Python 装饰器形式拦截 LLM agent 的工具调用：Pydantic V2 严格模式参数校验、剥离签名外参数（ghost args）、结构化错误携带 fix_hints 供模型重试。后续门控层涵盖 RBAC/限速/成本预算的授权、文件路径与网络出口隔离（E2B/Docker/Modal 沙箱）、PII 与密钥脱敏及 JSONL 审计日志，并为 stdio 注入、SSRF 等 MCP CVE 提供专用守卫。面向为 Python 工具与 MCP 服务器、编码 agent 接入防护的开发者，需 Python 3.11+。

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

- 单装饰器集成：严格校验、幽灵参数剥离、自愈式 fix_hints 重试
- Validate/Authorize/Isolate/Sanitize/MCP guards 五层门控链
- 23 个适配器模块覆盖 LangChain、OpenAI Agents SDK、Anthropic 等 19 个框架
- 不可逆动作控制：审批升级、审批账本（内存/SQLite）与 EffectGuard 幂等保护

## 适用场景

- 拦截模型发送的错误类型或编造参数的工具调用
- 为 MCP 服务器加防护，阻止 shell/安装器注入类 CVE 攻击路径
- agent 执行敏感工具前引入人工审批与幂等保护
- 对工具输出做 PII/密钥脱敏并保留审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L170: The decorator is **in-process**: not a proxy, a gateway or a sidecar. It runs inside the
> L194: ## Framework support

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 23, 24, 25, 27, 27]
```

2026-11-25 18 → 2026-12-24 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `987b619150bc` · [字段定义](../../DATASET.md)*
