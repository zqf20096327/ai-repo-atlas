# OWASP/www-project-agent-memory-guard

⭐ 214 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**为 AI agent 提供内存投毒的运行时防御**

OWASP 官方 Lab 项目，针对 ASI06（内存与上下文投毒）的参考实现。以 Python 库形式部署在 agent 与其内存存储之间，对每次内存写入做检测：SHA-256 完整性基线、提示注入/密钥泄露/受保护键篡改/尺寸异常/自我强化循环检测器，配合 YAML 声明式策略执行 allow/redact/quarantine/block 动作，并输出结构化 SecurityEvent 与快照回滚。无 API key、无外部调用、本地运行。提供 LangChain 中间件及 OpenAI Agents、AutoGen、mem0、CrewAI 集成示例，附带 amg-bench 评测工具。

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

- 写入内存前的检测器管道与 YAML 策略强制执行
- 自带 AMSB 基准：三方法适配器对任意内存系统打 resilience 分与评级
- source_class 来源分类、自我强化冷却期、retire_if 回滚机制
- OpenTelemetry 导出与 NIST AI RMF/EU AI Act 合规映射文档

## 适用场景

- 为 LangChain/CrewAI 等框架的 agent 内存加防护
- 用 amg-bench 评估现有内存系统抗投毒能力
- 安全团队对 agent 内存操作做审计与回滚

## 场景标签

`Agent 记忆` `模型评测` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 187 --> 216
    line [190, 191, 193, 189, 200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 214]
```

2026-10-27 190 → 2026-11-29 214（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1c5e0be0bd5c` · [字段定义](../../DATASET.md)*
