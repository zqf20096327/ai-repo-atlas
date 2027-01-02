# OWASP/www-project-agent-memory-guard

⭐ 224 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库（OWASP ASI06）**

OWASP 官方 Lab 项目，作为 ASI06（记忆与上下文投毒）的参考实现。以中间件形式置于 agent 与记忆存储之间，对每次写入运行检测器流水线（提示注入、敏感数据泄露、受保护键篡改、尺寸异常、自我强化循环）并按 YAML 策略执行 allow/redact/quarantine/block。无 API key、无外部调用、本地运行。提供 LangChain 中间件及 OpenAI Agents、AutoGen、mem0、CrewAI 集成示例，附带自有的记忆安全基准 amg-bench。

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

- 对记忆写入的检测流水线与 YAML 策略动作（allow/redact/quarantine/block）
- 无 API key、无外部调用，本地运行，README 报告中位延迟 62 µs
- LangChain 的 GuardedChatMessageHistory/Middleware 适配及多框架集成示例
- 四类 source_class 溯源、SecurityEvent 取证输出与快照回滚

## 适用场景

- 为持久化记忆的 AI agent 加装记忆投毒防御层
- 用 amg-bench 给自有记忆系统做韧性评级
- 按 NIST AI RMF / EU AI Act 做合规映射时引入记忆治理控制

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 213 --> 225
    line [214, 216, 219, 220, 221, 222, 224, 224]
```

2026-12-03 214 → 2027-01-02 224（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2a9f4e96263d` · [字段定义](../../DATASET.md)*
