# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**给 AI agent 记忆做运行时防投毒检测的安全库**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的运行时防御实现：以中间件形式位于 agent 与记忆存储之间，对每次写入运行检测器管线（提示注入、敏感数据泄露、受保护键篡改、尺寸异常、自我强化循环）并按 YAML 策略执行 allow/redact/quarantine/block。无需 API key、本地运行、中位延迟 62µs。提供 LangChain 中间件及 OpenAI Agents、AutoGen、mem0、CrewAI 集成示例，附带 amg-bench 基准工具可给任意记忆系统打分。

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

- 对记忆写入的检测管线与 YAML 策略（allow/redact/quarantine/block）
- SHA-256 基线检测不可变键的带外篡改
- 每次决策输出结构化 SecurityEvent，支持快照回滚
- amg-bench 基准工具可对 mem0/Letta/Zep 等记忆系统评分

## 适用场景

- 防止投毒载荷写入 agent 记忆并在上下文重置后存活
- 给 LangChain agent 的聊天历史和工具输出加防护中间件
- 按 NIST AI RMF / EU AI Act 做记忆安全合规映射

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-27"]
    y-axis "stars" 213 --> 223
    line [214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-28 214 → 2026-12-27 222（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ebfccc5fbc2d` · [字段定义](../../DATASET.md)*
