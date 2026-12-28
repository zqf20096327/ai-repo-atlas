# chhayankjain/agentprobe-toolkit

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chhayankjain/agentprobe-toolkit) · [官网](https://agentprobe-toolkit.pages.dev/) · 个人维护

**给 LLM agent 做故障注入测试的 pytest 工具包**

AgentProbe 是面向 LLM agent 的故障注入与回归测试工具包：包装 agent 已有的工具，按声明注入确定性故障（超时、限流、异常、错误数据、延迟），检查工具错误是否被正确传递、模型循环是否被停止、用户是否得到回复。模型回复由脚本化 fake LLM 驱动，离线运行、无需 API key，结果可复现；未被执行到的场景标记为未测试而非通过。以 pytest 插件形式提供，含 OpenTelemetry 探针 span、Prometheus 导出器与 JSON 报告。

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

- 对 agent 工具做确定性故障注入（fail_first/always_fail/returns/slow/with_probability）
- 脚本化模型回复，离线运行且无需 API key，结果可复现
- pytest 插件与 CI 门禁：报告不匹配真实运行时使 CI 失败
- OpenTelemetry 探针 span 与 Prometheus 导出

## 适用场景

- 在 CI 中拦截 agent 吞掉工具错误、无限循环或空回复等回归
- 针对支付服务宕机等已知故障场景编写确定性故障测试
- 对第三方 LangGraph agent 做工具异常可靠性排查

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L47: - **It tests your code, not the model.** The sweep scripts the model's replies, so every run gives the same result 
> L49: Works with LangChain and LangGraph agents, and apps that call the OpenAI Python SDK or LiteLLM directly, with no La

## 星数曲线

```mermaid
xychart-beta
    title "chhayankjain/agentprobe-toolkit 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 19
    line [10, 12, 14, 16, 18, 18]
```

2026-12-21 10 → 2026-12-28 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ff7d55eb39d` · [字段定义](../../DATASET.md)*
