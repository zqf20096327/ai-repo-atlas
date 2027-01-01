# OWASP/www-project-agent-memory-guard

⭐ 224 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**为 AI Agent 记忆投毒攻击提供运行时防护的 Python 库**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的参考实现。以中间件形式置于 Agent 与其记忆存储之间，对每次写入执行检测器流水线与声明式策略：内置提示注入、密钥/PII 泄露、受保护键篡改、尺寸异常与自我强化循环检测，动作支持 allow/redact/quarantine/block。本地运行、无需 API key、无外部调用。提供 LangChain 集成包、OpenAI Agents/AutoGen/mem0/CrewAI 示例，并附带 amg-bench 基准工具为任意记忆系统评分。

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

- 针对记忆投毒的运行时检测，攻击在上下文重置后仍可被捕获
- YAML 声明式策略与 SHA-256 完整性基线
- 带 source_class 溯源、SecurityEvent 取证快照与回滚
- amg-bench 基准可对 mem0/Letta/Zep 等任意记忆系统评分

## 适用场景

- 为生产环境 Agent 的持久记忆层加防护
- 满足 NIST AI RMF / EU AI Act 合规映射需求
- 用 AMSB 基准评估自家记忆栈的抗投毒能力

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
    x-axis ["2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 213 --> 225
    line [214, 216, 219, 220, 221, 222, 224, 224]
```

2026-12-02 214 → 2027-01-01 224（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `150e24ca5060` · [字段定义](../../DATASET.md)*
