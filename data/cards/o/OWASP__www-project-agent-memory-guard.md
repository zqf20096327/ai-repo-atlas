# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**给 AI Agent 的记忆投毒运行时防御库（OWASP ASI06）**

OWASP 官方 Lab 项目，作为 ASI06（记忆与上下文投毒）的参考实现：位于 Agent 与其记忆存储之间，对每次写入运行检测器管道与声明式策略，支持 allow/redact/quarantine/block 动作；攻击可在上下文重置后存活的场景下拦截。提供 SHA-256 完整性基线、提示注入/敏感信息泄漏/受保护键篡改/尺寸异常/自我强化环检测、结构化安全事件与快照回滚，无 API key、本地运行。以 PyPI 包分发，附带 LangChain 中间件、AMSB 基准与 YAML 策略配置。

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

- 写入拦截式检测器管道 + YAML 声明式策略（allow/redact/quarantine/block）
- LangChain GuardedChatMessageHistory 中间件与框架无关 MemoryStore 协议
- AMSB 基准（amg-bench）可对 mem0/Letta/Zep 等记忆系统评分
- source_class 来源分级与 OpenTelemetry/SIEM 事件导出

## 适用场景

- 为 LangChain/AutoGen/CrewAI Agent 的持久记忆加防护中间件
- 安全团队复现并评分自家记忆栈的投毒韧性
- 合规场景下将记忆防护控制映射到 NIST AI RMF / EU AI Act

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 210 --> 223
    line [211, 212, 214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-25 211 → 2026-12-24 222（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `064574daa357` · [字段定义](../../DATASET.md)*
