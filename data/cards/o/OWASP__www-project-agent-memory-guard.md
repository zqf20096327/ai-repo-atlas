# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**拦截 AI agent 记忆投毒的运行时防护库**

OWASP 官方 Lab 项目，作为 ASI06（记忆与上下文投毒）的参考实现：在 agent 与记忆存储之间筛查每次读写，内置提示注入、敏感数据泄漏、受保护键篡改、尺寸异常与自我强化循环检测器，按 YAML 声明策略执行 allow/redact/quarantine/block，并输出结构化 SecurityEvent 支持取证与回滚。以 PyPI 包分发，本地运行无需 API key，提供 LangChain 中间件及 OpenAI Agents、AutoGen、CrewAI、mem0 集成示例，附自研弹性基准 amg-bench。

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

- 运行时筛查记忆读写操作，防护可在上下文重置后存活的投毒
- 内置 5 类检测器 + YAML 策略映射到 allow/redact/quarantine/block
- 每次决策输出结构化 SecurityEvent，支持快照回滚与 SIEM 关联
- 提供 amg-bench 命令行，按三方法适配器给任意记忆系统评级

## 适用场景

- 为持久化记忆的 agent 加装记忆投毒防护中间件
- 按 AMSB 基准给自己的记忆系统打弹性分
- 按 NIST AI RMF / EU AI Act 映射做合规审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 211 --> 223
    line [212, 214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-26 212 → 2026-12-25 222（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `26fab6080839` · [字段定义](../../DATASET.md)*
