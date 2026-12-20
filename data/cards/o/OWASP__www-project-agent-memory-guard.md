# OWASP/www-project-agent-memory-guard

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**给 AI Agent 记忆写入做运行时投毒防御的安全库**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）：在 Agent 与其记忆存储之间插入检查层，对每次写入运行检测器（提示注入、密钥/PII 泄漏、受保护键篡改、尺寸异常、自我强化循环）并按 YAML 策略执行 allow/redact/quarantine/block。无 API key、无外部调用、本地运行，中位延迟 62 µs。附带 55 案例基准与框架中立的 AMSB 评分器（amg-bench）。提供 LangChain 中间件及 OpenAI Agents/AutoGen/mem0/CrewAI 集成示例。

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

- 每次记忆写入经检测器管线 + 声明式 YAML 策略（allow/redact/quarantine/block）
- 本地运行，无 API key 与网络调用，中位延迟 62 µs
- SHA-256 基线检测不可变键篡改，SecurityEvent 结构化取证与快照回滚
- amg-bench 框架中立评分器，可对 mem0/Letta/Zep 等记忆系统评级

## 适用场景

- 为长期记忆 Agent 拦截跨会话存活的记忆投毒攻击
- 用 amg-bench 给自有记忆栈做韧性评分
- 按 NIST AI RMF / EU AI Act 做合规映射
- 通过 OpenTelemetry 导出每次守卫决策到 SIEM

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20"]
    y-axis "stars" 207 --> 222
    line [208, 209, 210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 221]
```

2026-11-21 208 → 2026-12-20 221（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `485b9820b449` · [字段定义](../../DATASET.md)*
