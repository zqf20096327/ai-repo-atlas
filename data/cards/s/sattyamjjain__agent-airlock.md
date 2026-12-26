# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**AI Agent 工具调用的进程内校验与安全防护层**

以 Python 装饰器形式在工具调用执行前插入校验层：Pydantic V2 严格模式参数校验、幽灵参数剥离、携带 fix_hints 的结构化错误以便模型重试；另有 RBAC、速率限制、路径与网络出口检查、PII 脱敏、JSONL 审计日志、审批台账与幂等执行守卫等分层机制。进程内运行，非代理/网关；为 19 个框架提供 23 个适配模块。要求 Python 3.11+，Apache 2.0 许可。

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

- 一个装饰器即可接入，严格模式校验并剥离签名外参数
- 拦截返回结构化错误与 fix_hints，供模型自愈重试
- 23 个适配模块覆盖 LangChain、OpenAI Agents SDK 等 19 个框架
- 内置针对 MCP stdio 注入、DNS rebinding、SSRF 等 CVE 的守卫

## 适用场景

- 给 LLM Agent 的工具函数加参数与权限校验
- 为 MCP 服务器增加工具调用前安全检查
- 对敏感工具接入人工审批与幂等执行控制
- 脱敏模型可见的工具输出中的 PII 与密钥

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L62: The decorator runs a fixed sequence of gates before your function and sanitises after it.
> L198: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 23, 24, 25, 27, 27]
```

2026-11-27 18 → 2026-12-26 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a7c177ebe193` · [字段定义](../../DATASET.md)*
