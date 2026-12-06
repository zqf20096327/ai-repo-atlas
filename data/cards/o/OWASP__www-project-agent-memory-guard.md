# OWASP/www-project-agent-memory-guard

⭐ 214 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防护库（OWASP ASI06 参考实现）**

在 agent 与其记忆存储之间插入检查层：每次记忆写入经过提示注入、敏感数据泄露、受保护键篡改、尺寸异常、自我强化循环等检测器，并按 YAML 声明策略执行 allow/redact/quarantine/block；SHA-256 基线检测不可变键的越权改动，每次决策输出结构化 SecurityEvent 供 SIEM 关联。无需 API key 与外部调用，本地运行。附带 AMSB 基准（amg-bench）可对任意记忆系统评分，并为 LangChain、OpenAI Agents、AutoGen、CrewAI、mem0 提供集成示例。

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

- 每次记忆写入经检测器与 YAML 声明策略，支持 allow/redact/quarantine/block
- SHA-256 基线与受保护键机制，检测跨上下文重置存活的投毒
- amg-bench 基准对任意记忆系统输出 0-100 韧性分数与等级
- 为 LangChain/OpenAI Agents/AutoGen/CrewAI/mem0 提供集成适配

## 适用场景

- 给持久化记忆的 AI agent 加一层防记忆投毒的运行时检查
- 按 OWASP ASI06 加固 agent 记忆栈
- 用 amg-bench 给自研记忆系统做韧性评分
- 通过 SecurityEvent 与 OpenTelemetry 接入安全审计流程

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 
> L151: ## Framework integrations

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 187 --> 217
    line [189, 200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 214]
```

2026-11-06 189 → 2026-12-06 214（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b91389a2dc2d` · [字段定义](../../DATASET.md)*
