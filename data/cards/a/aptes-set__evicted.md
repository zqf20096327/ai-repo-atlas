# aptes-set/evicted

⭐ 4 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/aptes-set/evicted) · 个人维护

**检测 LLM 上下文中系统规则被裁剪丢失的轻量守护库**

面向 AI Agent 开发者的调试/可观测性工具：通过 anchor（pin 声明的必须始终在 payload 中的规则）机制，在调用前预检（preflight）或追溯 trace（inspect），识别规则从未进入 payload、在轮次间消失、超出预算三类问题，输出 JSON 化的 verdict。零必需依赖，可选 tiktoken 提供精确计数；提供 LangChain 的 trim_messages/BaseChatModel 钩子自动接入。限制：无法做根因分析、无语义理解、MCP 工具层不可见、无 tiktoken 时 token 数为估算值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- anchor/pin 机制可在第 1 轮前发现规则从未进入 payload
- 三种检查（anchor_missing/rule_lost/over_budget）输出稳定 JSON verdict
- evicted.suggest 从 trace 反推可被裁剪的指令并生成 anchors.yaml
- 写入前自动脱敏 API key、JWT、邮箱等，可关闭纯文本存储

## 适用场景

- 排查多轮对话中 Agent 违反系统提示规则的问题
- 上线前预检 payload 是否会丢失安全约束
- 分析夜间批处理任务的 trace 找出被裁剪的行为规则

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L40: evicted.install()          # hooks LangChain's trim_messages / BaseChatModel if importable
> L107: - **Not a framework.** It does not build your context. It watches it go by.

## 星数曲线

```mermaid
xychart-beta
    title "aptes-set/evicted 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-18 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `802bbf80cad0` · [字段定义](../../DATASET.md)*
