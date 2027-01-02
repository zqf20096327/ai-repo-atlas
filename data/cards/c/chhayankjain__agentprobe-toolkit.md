# chhayankjain/agentprobe-toolkit

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chhayankjain/agentprobe-toolkit) · [官网](https://agentprobe-toolkit.pages.dev/) · 个人维护

**LLM agent 工具故障注入测试库：pytest 中离线检验容错**

Python 库，包装 agent 已有工具并注入确定性故障（超时、限流、API 错误、空回复、死循环、截断的工具调用），在不调用真实模型、无需 API key 的情况下检验应用自身的错误处理，并输出报告；未被执行的场景标记为 not tested 而非通过。提供 pytest 插件与回归测试门禁，装 OpenTelemetry 时输出 probe span。兼容 LangChain/LangGraph 及直接调用 OpenAI/Anthropic SDK 或 LiteLLM 的应用；Python 3.11+。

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

- 离线故障注入：脚本化模型回复，无需 API key，结果可复现
- 5 类故障场景（fail_first/always_fail/returns/slow/with_probability）+ 自定义异常类型
- 断言覆盖答案、运行行为与工具调用序列，未触发的故障报告为 not tested
- pytest 插件、回归测试门禁与 OpenTelemetry/Prometheus 可观测性导出

## 适用场景

- 在 CI 中固化 agent 对工具故障的处理为回归测试
- 故意让支付等服务故障，检验 agent 是否如实上报
- 发现 agent 死循环调用工具、空回复等未覆盖路径

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: AgentProbe Toolkit runs your Python agent through tool failures, runaway loops and empty replies offline in pytest.
> L53: Works with LangChain and LangGraph agents, and apps that call the OpenAI SDK, the Anthropic SDK or LiteLLM directly

## 星数曲线

```mermaid
xychart-beta
    title "chhayankjain/agentprobe-toolkit 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 26
    line [10, 12, 14, 16, 18, 25, 25]
```

2026-12-21 10 → 2027-01-02 25（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6d1abbb062d1` · [字段定义](../../DATASET.md)*
