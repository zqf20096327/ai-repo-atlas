# sattyamjjain/agent-airlock

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**AI agent 工具调用的类型校验与契约层库**

以装饰器形式在进程内为 AI agent 工具调用建立契约：默认执行 Pydantic V2 严格模式参数校验、剥离签名外的幽灵参数、返回带 fix_hints 的结构化错误供模型自愈重试；可选 RBAC、速率限制、路径与网络出口校验、PII/密钥掩码、JSON-Lines 审计日志及多后端沙箱执行。为 LangChain、LangGraph、OpenAI Agents SDK 等 19 个框架提供适配器模块，亦可用于 MCP 服务器。Python 3.11+，Apache 2.0 许可。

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

- @Airlock() 单装饰器接入，严格模式校验 + ghost-argument 剥离 + 自愈重试提示
- 授权层提供 RBAC、令牌桶限流、时间窗口与按模型档位的成本预算
- 输出消毒含 PII 与已知密钥掩码、输出截断与 JSON-Lines 审计日志
- 为 LangChain、LangGraph、OpenAI Agents SDK、PydanticAI 等 19 个框架提供适配器

## 适用场景

- 给 agent 工具函数加参数校验，拦截模型发来的错误类型与多余参数
- 对 MCP 服务器的工具调用做注入防护与安全策略控制
- 在 LLM 调用敏感工具（如资金转账）前接入人工审批与一次性执行守卫

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L62: The decorator runs a fixed sequence of gates before your function and sanitises after it.
> L199: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-22 18 → 2026-12-21 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `78c727b164a2` · [字段定义](../../DATASET.md)*
