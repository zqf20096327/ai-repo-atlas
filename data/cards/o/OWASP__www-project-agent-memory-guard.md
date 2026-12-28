# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防护库（OWASP ASI06）**

OWASP 官方 Lab 项目，针对 ASI06 记忆与上下文投毒的运行时防御：位于 agent 与记忆存储之间，对每次写入执行检测器流水线与声明式策略，动作包括 allow/redact/quarantine/block。内置 SHA-256 完整性基线、提示注入/敏感信息泄露/尺寸异常/自我强化循环检测，并输出结构化 SecurityEvent 供 SIEM 关联。无 API key、无外部调用、本地运行。提供 LangChain 中间件及 OpenAI Agents/AutoGen/mem0/CrewAI 集成示例，附带 amg-bench 评分工具与 Colab/Codespaces 演示。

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

- 每次记忆写入经检测器流水线与 YAML 策略执行 allow/redact/quarantine/block
- SHA-256 基线检测不可变键篡改，支持快照回滚与 SecurityEvent 审计
- LangChain 中间件 GuardedChatMessageHistory 及多框架适配器
- amg-bench 对任意记忆系统按 remember/recall/context_reset 适配器评分

## 适用场景

- 为持久化记忆的 agent 增加记忆投毒防护
- 按 OWASP ASI06 要求加固现有 agent 记忆栈
- 用 amg-bench 评估 mem0/Letta/Zep 等记忆系统的抗投毒能力

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-28"]
    y-axis "stars" 213 --> 223
    line [214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-29 214 → 2026-12-28 222（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7d2cc52c031f` · [字段定义](../../DATASET.md)*
