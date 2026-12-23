# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**为 AI agent 提供运行时记忆投毒防御的安全库**

OWASP 官方 Lab 项目，作为 ASI06（记忆与上下文投毒）的参考实现：在 agent 与记忆存储之间插入拦截层，用检测器管线加 YAML 声明式策略过滤每次写入/读取，支持 SHA-256 完整性基线、来源类别溯源、自我强化冷却与 retire_if 回滚。无需 API key，本地运行，中位延迟 62µs。以 PyPI 包提供，附带 amg-bench 基准工具与 Memory Poisoning Lab 在线演示。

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

- 内置检测器覆盖提示注入、敏感数据泄露、受保护键篡改、大小异常与自我强化循环
- YAML 策略将发现映射为 allow/redact/quarantine/block 动作
- 提供 LangChain 中间件及 OpenAI Agents/AutoGen/mem0/CrewAI 集成
- 附带 amg-bench 基准，可对 mem0/Letta/Zep 等记忆系统打分

## 适用场景

- 给持久化记忆的 agent 加一道防记忆投毒的运行时防线
- 上下文重置后仍需拦截已植入记忆的攻击
- 通过 OpenTelemetry 导出与 SIEM 关联安全事件

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 209 --> 223
    line [210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-24 210 → 2026-12-23 222（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `185c6199d3a2` · [字段定义](../../DATASET.md)*
