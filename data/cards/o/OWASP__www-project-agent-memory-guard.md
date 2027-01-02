# OWASP/www-project-agent-memory-guard

⭐ 224 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**拦截 AI agent 记忆投毒的运行时防护中间件**

面向 AI agent 记忆持久层的运行时安全组件，对应 OWASP ASI06（记忆与上下文投毒）：在 agent 与记忆存储之间筛查每次写入/读取操作，内置提示注入、敏感数据泄漏、受保护键篡改、尺寸异常、自我强化循环等检测器，配合 YAML 声明式策略输出 allow/redact/quarantine/block 动作。每次决策产生结构化 SecurityEvent，支持 OpenTelemetry 导出与快照回滚；自持 55 案例基准与框架中立的 AMSB 评分工具 amg-bench。无需 API key、本地运行，pip 安装，为 LangChain/OpenAI Agents/AutoGen/CrewAI/mem0 提供集成示例。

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

- 拦截可跨上下文重置存活的记忆投毒写入，本地运行无外部调用
- SHA-256 完整性基线 + 多类内置检测器 + YAML 策略动作（allow/redact/quarantine/block）
- 四类 source_class 来源标记与自我强化冷却检测
- amg-bench 可为任意实现三方法适配器的记忆系统打 0–100 韧性分与等级

## 适用场景

- 给 LangChain agent 的记忆层加防护中间件，筛查工具输出再入记忆
- 按 OWASP ASI06 为 agent 记忆系统做安全评分与整改
- 为安全团队生成记忆写入的审计事件并对接 SIEM

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Runtime defense that catches memory poisoning — even after a context reset.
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ab7726f51af3` · [字段定义](../../DATASET.md)*
