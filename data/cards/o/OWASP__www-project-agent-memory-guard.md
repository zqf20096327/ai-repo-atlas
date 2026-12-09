# OWASP/www-project-agent-memory-guard

⭐ 216 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库（OWASP ASI06 参考实现）**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的参考实现：作为中间件位于 agent 与记忆存储之间，对每次记忆写入运行检测器管线与声明式策略（YAML 规则映射到 allow/redact/quarantine/block）。内置提示注入、密钥/PII 泄漏、受保护键篡改、尺寸异常、自我强化循环检测器；每次决策输出结构化 SecurityEvent，支持快照回滚。纯本地运行，无需 API key，中位延迟 62 µs。附带 AMSB 基准（amg-bench）可对任意记忆系统评分。限制：strict 预设无持久化检测器，自身基准评为 D 级。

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

- 每次记忆写入经检测器管线与 YAML 策略 enforcement（allow/redact/quarantine/block）
- 无需 API key、无外部调用，本地运行，中位延迟 62 µs
- GuardedChatMessageHistory 等中间件与 MemoryStore 协议，覆盖多框架集成
- 自带 AMSB 基准与 amg-bench CLI，可对任意记忆系统打分

## 适用场景

- 为 LangChain/OpenAI Agents/AutoGen/CrewAI/mem0 的记忆层加防护
- 拦截植入记忆并在上下文重置后仍存活的攻击载荷
- 用 amg-bench 给现有记忆栈做投毒韧性评分
- 通过 SecurityEvent 与 OpenTelemetry 接入 SIEM 审计

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09"]
    y-axis "stars" 199 --> 217
    line [200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 216, 216]
```

2026-11-10 200 → 2026-12-09 216（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f096997c708b` · [字段定义](../../DATASET.md)*
