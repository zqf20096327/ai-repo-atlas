# OWASP/www-project-agent-memory-guard

⭐ 214 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防护库，对应 OWASP ASI06**

Python 库形式的安全组件，置于 agent 与其记忆存储之间，对每次写入运行检测器管线（提示注入、密钥/PII 泄漏、受保护键篡改、尺寸异常、自我强化循环）并按 YAML 声明式策略执行 allow/redact/quarantine/block 动作。提供 SHA-256 完整性基线、source_class 来源分类、SecurityEvent 取证输出与快照回滚。为 LangChain、OpenAI Agents、AutoGen、CrewAI、mem0 提供集成示例与中间件包，无需 API key、本地运行。附带 55 案例基准与 amg-bench 评分工具，strict 预设的延迟激活攻击缺口在其自身基准中被标为 D 级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对记忆写入运行注入/泄漏/篡改等检测器管线，支持 allow/redact/quarantine/block 策略动作
- 内置 55 案例安全基准与 amg-bench 工具，可对任意记忆系统按适配器打 0-100 分与等级
- 为 LangChain/OpenAI Agents/AutoGen/mem0/CrewAI 提供集成示例与 LangChain 中间件包
- 无需 API key、无外部调用，README 报告中位延迟 62 µs

## 适用场景

- 为持久化记忆的 AI agent 加一道记忆投毒运行时防护
- 用 amg-bench 给自己的记忆系统/后端做抗投毒评分
- 通过 SecurityEvent 与 OpenTelemetry 导出做 SIEM 关联与取证
- 按 NIST AI RMF / EU AI Act 映射整理合规材料

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 187 --> 217
    line [193, 189, 200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 214]
```

2026-11-02 193 → 2026-12-05 214（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f8827c2a43e5` · [字段定义](../../DATASET.md)*
