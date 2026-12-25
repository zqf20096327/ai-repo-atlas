# sid732/citation-needed

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sid732/citation-needed) · [官网](https://pypi.org/project/citation-needed/) · 个人维护

**为 LangGraph 多智能体运行做声明溯源与无出处标记的库**

嵌入 LangGraph 多智能体流程的声明溯源工具：通过回调记录每次运行，追踪数字、日期、代码、名称在智能体交接中的首次来源，对无工具结果支撑的声明标记 [citation needed]，给出 grounded/relayed/computed/laundered/mutated/fabricated 六级判定。提供 citation_gate 节点将违规声明回传智能体重写，两次后转入人工 interrupt 处理；可选 ModelJudge 让模型复核换说法的声明。检查过程本身不做模型调用。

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

- 六级声明判定（grounded 到 fabricated），无出处标记 [citation needed]
- citation_gate 节点将违规声明回传智能体，两次失败后人工 interrupt 审批
- 检查一次运行 36-76 毫秒且不调用模型，可选 ModelJudge 复核换说法的声明
- 支持 --json/--html 报告输出与 --fail-on 退出码用于流程门禁

## 适用场景

- 审计多智能体研究中被接力放大的错误数字与日期
- 在保险申诉信等生成流程中拦截无出处的声明
- CI 中以退出码门禁阻止带 fabricated/mutated 声明的运行通过

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: Trace every claim in a LangGraph multi-agent run back to the tool result it came from, and flag the claims that have
> L43: For a graph with a checkpointer that keeps messages in state, `trace_from_history(graph, config)` builds the same t

## 星数曲线

```mermaid
xychart-beta
    title "sid732/citation-needed 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f6f3223f5ff4` · [字段定义](../../DATASET.md)*
