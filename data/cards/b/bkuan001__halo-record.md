# bkuan001/halo-record

⭐ 86 · Python · Apache-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/bkuan001/halo-record) · [官网](https://pypi.org/project/halo-record/) · 个人维护

**为 AI agent 生成防篡改审计记录的 Python 库**

以哈希链的 Runtime Record 记录 agent 的工具调用、模型调用、数据访问与审批动作，支持追加写入；HTML Runtime Report 在读者浏览器中重算哈希链以校验记录未被改动，另有 `halo verify` 命令直接校验 JSONL。零运行时依赖、仅标准库，可选 witness 检查点与 RFC 3161 时间戳。提供原生 recorder、MCP 拦截器、LangChain 回调、OTel 适配等接入路径，记录内容做密钥/PII 掩码摘要。作者注明哈希链不能证明所有动作都被捕获。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 哈希链 Runtime Record：任何持检查点方可验证记录未被改动
- Runtime Report 在浏览器端重算哈希链，`halo verify` 可独立校验 JSONL
- 零运行时依赖（仅标准库），默认无网络调用
- 接入路径覆盖 MCP、LangChain/LangGraph、OpenTelemetry GenAI spans、网关日志

## 适用场景

- 客户安全团队质询“agent 对我们的数据做了什么”时提供可自查的报告
- 对照 ISO 42001、EU AI Act 记录条款准备审计材料
- 为自家 agent 的工具调用留存防篡改日志

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Tamper-evident **audit trails for AI agents** — hash-chained Runtime Records, rendered as a Runtime Report your cust
> L13: The record format is open and free to implement. This package is the reference implementation: recorder, verifier, 

## 星数曲线

```mermaid
xychart-beta
    title "bkuan001/halo-record 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-20", "2026-12-01"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-10-29 85 → 2026-12-01 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `62ef62fe37d0` · [字段定义](../../DATASET.md)*
