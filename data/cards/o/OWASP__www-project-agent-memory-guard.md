# OWASP/www-project-agent-memory-guard

⭐ 216 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库，面向 agent 开发者**

OWASP 官方 Lab 项目，作为 ASI06（记忆与上下文投毒）的参考实现：在 agent 与其记忆存储之间拦截每次读写操作，通过提示注入、敏感数据泄露、受保护键篡改、体积异常、自我强化循环等检测器与 YAML 声明式策略，执行 allow/redact/quarantine/block 动作，并输出结构化 SecurityEvent 供 SIEM 关联。纯本地运行，无 API key、无外部调用。附带 AMSB 基准可对任意记忆系统打分，amg-bench 命令可复现。提供 LangChain、OpenAI Agents、AutoGen、mem0、CrewAI 集成示例。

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

- 运行时拦截记忆读写，检测器+YAML 策略输出 allow/redact/quarantine/block
- SHA-256 基线检测不可变键的带外篡改，快照支持回滚
- source_class 来源分类（external_tool/user_input/agent_authored/system）随事件溯源
- AMSB 基准对任意记忆系统按三方法适配器打 0-100 分与字母等级

## 适用场景

- 为 LangChain/AutoGen 等 agent 的持久记忆加入投毒防御
- 用 amg-bench 给自己的记忆系统做韧性评级
- 将 SecurityEvent 接入 SIEM 做 agent 安全审计与合规映射

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 187 --> 218
    line [189, 200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 216]
```

2026-11-07 189 → 2026-12-07 216（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `815e8a9b047d` · [字段定义](../../DATASET.md)*
