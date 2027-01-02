# chhayankjain/agentprobe-toolkit

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/chhayankjain/agentprobe-toolkit) · [官网](https://agentprobe-toolkit.pages.dev/) · 个人维护

**给 LLM agent 做工具故障注入测试的 pytest 工具包**

Python 测试工具包：包装 agent 已使用的工具，按场景注入确定性故障（超时、限流、异常、空返回、慢响应），并检查 agent 的处理行为而非措辞；无法触达的场景报告为未测试而非通过。模型回复被脚本化，运行无需 API key，可在 CI 离线执行；提供 pytest 插件、断言集合、OpenTelemetry span 与 Prometheus 导出。支持 LangChain/LangGraph 及直接调用 OpenAI SDK/LiteLLM 的应用。源自同行评审论文，MIT 许可，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性故障注入：fail_first/always_fail/slow/returns 等场景按序施加
- 模型回复脚本化，测试无需 API key，结果可复现
- 内置 pytest 插件与 probe fixture，报告可写入 JSON 并用于 CI 门禁
- OpenTelemetry span 与 Prometheus 导出（[observability] extra）

## 适用场景

- 在 CI 中回归测试 agent 对工具故障的恢复逻辑
- 上线前验证 agent 是否会在工具报错时吞错并谎报成功
- 检测 agent 是否陷入无限工具调用循环并验证调用上限生效

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L51: Works with LangChain and LangGraph agents, and apps that call the OpenAI Python SDK or LiteLLM directly, with no La
> L20: AgentProbe Toolkit runs your Python agent through tool failures, runaway loops and empty replies offline in pytest.
> L64: |`[observability]`|`AgentProbeTracer` (OTLP export), the Prometheus exporter, the fault injectors and the failure c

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5a7913709ae3` · [字段定义](../../DATASET.md)*
