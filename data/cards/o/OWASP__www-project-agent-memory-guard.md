# OWASP/www-project-agent-memory-guard

⭐ 215 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防御库（OWASP ASI06 参考实现）**

OWASP 官方 Lab 项目，针对 ASI06 记忆与上下文投毒的运行时防御：位于 agent 与记忆存储之间，对每次写入运行检测器（提示注入、密钥/PII 泄漏、受保护键篡改、大小异常、自我强化循环）并按 YAML 策略执行 allow/redact/quarantine/block 动作。无需 API key、无外部调用、本地运行。提供 LangChain 中间件与 OpenAI Agents/AutoGen/mem0/CrewAI 集成示例，附 55 案例基准与 amg-bench 评分工具、OpenTelemetry 导出与合规映射。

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

- 位于 agent 与记忆库之间，逐次写入检测并可拦截投毒
- 内置检测器：提示注入、敏感数据泄漏、受保护键篡改、大小异常、自我强化冷却
- YAML 声明式策略输出 allow/redact/quarantine/block 四种动作
- 附带 AMSB 基准与 amg-bench 工具，可对 mem0/Letta/Zep 等记忆系统打分

## 适用场景

- 给持久化记忆的 agent 加装记忆投毒拦截层
- 检测能穿越上下文重置的延迟激活型攻击
- 对自建记忆系统做投毒韧性基准评分
- 将 SecurityEvent 导出 SIEM 做取证与回滚

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  🏆 Official OWASP Lab Project · reference implementation for ASI06: Memory &amp; Context Poisoning
> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 19 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 187 --> 217
    line [190, 191, 193, 189, 200, 201, 202, 203, 204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 215]
```

2026-10-29 190 → 2026-12-01 215（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `529a9b0a546c` · [字段定义](../../DATASET.md)*
