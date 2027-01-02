# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**为 Python 开发者校验 AI agent 工具调用的进程内安全层**

以装饰器形式在 Python 工具执行前运行固定的门序列：Pydantic V2 严格模式参数校验、幽灵参数剥离、带 fix_hints 的自愈重试，以及授权（RBAC、限额、Cedar/Rego/CEL）、路径与网络出口检查、PII/密钥掩码和 JSON-Lines 审计日志；针对 MCP 相关 CVE 提供按项守卫。进程内运行，README 明确其非代理/网关。提供覆盖 19 个框架的 23 个适配器模块，包括 LangChain、OpenAI Agents SDK、Anthropic Claude Agent SDK。经 PyPI 安装，要求 Python 3.11+。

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

- 装饰器门序列：严格校验、幽灵参数剥离、fix_hints 自愈重试
- 授权层支持 RBAC、费率限额、时间窗与 Cedar/Rego/CEL 策略
- MCP 每-CVE 守卫：stdio 注入、OAuth、DNS 重绑定、SSRF 等
- 23 个适配器模块覆盖 19 个框架（LangChain、OpenAI Agents SDK 等）

## 适用场景

- 为 Python 工具加一层参数契约校验与人工审批
- 加固 MCP 服务器的工具调用路径
- 为 coding agent 的工具调用统一执行策略检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L172: The decorator is **in-process**: not a proxy, a gateway or a sidecar. It runs inside the

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2027-01-02"]
    y-axis "stars" 18 --> 28
    line [19, 20, 21, 23, 24, 25, 27, 27]
```

2026-12-03 19 → 2027-01-02 27（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2ac82904be6c` · [字段定义](../../DATASET.md)*
