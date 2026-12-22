# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库（OWASP ASI06）**

OWASP 官方 Lab 项目，针对 ASI06 记忆与上下文投毒的运行时防御：在 agent 与其记忆存储之间拦截每次写操作，经检测器管道与声明式策略处理，输出 allow/redact/quarantine/block。检测器覆盖提示注入、敏感信息泄露、受保护键篡改、尺寸异常与自我强化循环；每次决策产生结构化 SecurityEvent，支持快照回滚与 OpenTelemetry 导出。无 API key、无外部调用、本地运行。提供 pip 包及 LangChain/OpenAI Agents/AutoGen/mem0/CrewAI 集成，另附 amg-bench 基准工具。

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

- 拦截 agent 记忆写入的检测器管道（提示注入、PII 泄露、尺寸异常、自我强化循环）
- YAML 声明式策略映射为 allow/redact/quarantine/block 四种动作
- 无 API key、无外部调用，本地运行（README 称中位延迟 62 µs）
- 附 AMSB 基准工具 amg-bench 可为任意记忆系统打分

## 适用场景

- 为持久化记忆的 AI agent 加装记忆投毒防御
- 对接 LangChain/OpenAI Agents/AutoGen/mem0/CrewAI 的现有记忆栈
- 用 amg-bench 为自有记忆系统评估投毒韧性
- 输出 SecurityEvent 供 SIEM 关联与取证回滚

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 209 --> 223
    line [210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-23 210 → 2026-12-22 222（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `265a02858f22` · [字段定义](../../DATASET.md)*
