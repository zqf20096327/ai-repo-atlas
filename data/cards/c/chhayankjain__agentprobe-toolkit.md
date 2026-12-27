# chhayankjain/agentprobe-toolkit

⭐ 18 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/chhayankjain/agentprobe-toolkit) · [官网](https://agentprobe-toolkit.pages.dev/) · 个人维护

**给 LLM agent 做工具故障注入测试的 pytest 工具包**

AgentProbe 让开发者把自建的 agent 包裹起来，对其工具注入确定性的故障（超时、限流、异常、错误数据），校验 agent 对故障的响应，并把发现固化为可复现的 CI 回归测试。sweep 在离线、无 API key 条件下运行预设场景；fault-test API 配合 pytest 运行，结果区分观察、断言与推断，支持 OpenTelemetry span 与 JSON 报告导出。要求 Python 3.11+，sweep 需 [langchain] extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性故障注入：fail/timeout/rate_limit/api_error/malformed_output 等内置场景，可自定义异常
- 离线运行，无需模型或 API key，可嵌入任意 CI
- 结果区分观察/断言/推断，故障未触发的场景标记为 not exercised 而非 passed
- pytest 插件与 OpenTelemetry/Prometheus 可观测性集成

## 适用场景

- 在 CI 中验证 agent 对工具故障的行为不会退化
- 测试 agent 在限流、超时、服务宕机时是否如实告知用户
- 离线复现第三方 agent 框架中的故障路径

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: AgentProbe exercises your AI agent against tool failures, rate limits, malformed arguments and runaway model loops.
> L43: The sweep works with LangChain and LangGraph agents and apps that call the OpenAI Python SDK directly. Most apps ne

## 星数曲线

```mermaid
xychart-beta
    title "chhayankjain/agentprobe-toolkit 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 19
    line [10, 12, 14, 16, 18]
```

2026-12-21 10 → 2026-12-27 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `79766c33406f` · [字段定义](../../DATASET.md)*
