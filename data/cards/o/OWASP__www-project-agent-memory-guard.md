# OWASP/www-project-agent-memory-guard

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库（OWASP ASI06 参考实现）**

OWASP 官方 Lab 项目，位于 agent 与其记忆存储之间，对每次写入经检测器管线与声明式策略筛查：SHA-256 完整性基线、提示注入/敏感数据泄露/受保护键篡改/尺寸异常/自我强化循环等检测器，动作包括 allow/redact/quarantine/block，每次决策输出结构化 SecurityEvent 并支持快照回滚。无 API key、无外部调用，本地运行，自称中位延迟 62 µs。提供 LangChain 中间件及 OpenAI Agents/AutoGen/mem0/CrewAI 集成示例，附带 amg-bench 记忆安全基准与 Colab/Codespaces 演示。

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

- 检测器+YAML 策略管线拦截记忆投毒写入，支持上下文重置后仍存活的攻击
- LangChain GuardedChatMessageHistory 中间件与框架无关 MemoryStore 协议
- 内置 amg-bench 基准：55 案例，可对 mem0/Letta/Zep 等其他记忆系统评分
- source_class 来源溯源与 OpenTelemetry 导出，供 SIEM 关联

## 适用场景

- 为 LangChain/OpenAI Agents 等 agent 框架的记忆写入加防护层
- 本地运行检测提示注入与 PII 泄露进入持久记忆
- 用 amg-bench 给自家记忆系统做韧性评级
- 按 NIST AI RMF / EU AI Act 做合规映射

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 
> L190: Optional: pass `policy=Policy.strict()` or `on_violation="warn"|"strip"|"block"`. After the clinic, open an issue 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 203 --> 222
    line [204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 216, 219, 220, 221]
```

2026-11-17 204 → 2026-12-16 221（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bb01e8c9d25a` · [字段定义](../../DATASET.md)*
