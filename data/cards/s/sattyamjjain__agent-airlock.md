# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**AI agent 工具调用的进程内校验与安全门控库**

以一个装饰器在工具执行前拦截 AI agent 的调用：Pydantic V2 严格模式校验参数、剥离签名外的幽灵参数、返回带 fix_hints 的结构化错误供模型重试。内置授权（RBAC/限额/Cedar/Rego/CEL）、文件路径与网络出口检查、E2B/Docker/Modal 沙箱执行、PII 与密钥脱敏、审计日志及 MCP 按 CVE 的守卫。以 pip 包分发，Python 3.11+，Apache 2.0，另有覆盖 19 个框架的 23 个适配器模块。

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

- 装饰器集成：Pydantic 严格校验 + 幽灵参数剥离 + fix_hints 自愈重试
- 授权层支持 RBAC、速率限制、按模型档位的成本预算及 Cedar/Rego/CEL 策略
- 沙箱执行支持 E2B（sandbox=True）与 Docker、Modal、本地后端
- 23 个框架适配器，含 LangChain/LangGraph/OpenAI Agents/Anthropic Messages API

## 适用场景

- 给 LLM 可调用的 Python 工具函数加参数契约与安全门
- MCP server 在执行工具前拦截注入类 CVE 攻击载荷
- 对不可逆操作要求人工审批并防止重复执行
- 对工具输出做 PII/密钥脱敏并留审计日志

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
    x-axis ["2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 23, 24, 25, 27, 27]
```

2026-11-26 18 → 2026-12-25 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `dfdcddad04ba` · [字段定义](../../DATASET.md)*
