# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**给 AI Agent 的记忆投毒运行时防护库（OWASP ASI06）**

OWASP 官方 Lab 项目，针对 ASI06 记忆与上下文投毒的运行时防御：作为中间层位于 Agent 与记忆存储之间，每个写操作经检测器管线与声明式策略检查，动作包括 allow/redact/quarantine/block。提供提示注入、敏感数据泄露、受保护键篡改、尺寸异常、自我强化循环等检测，SHA-256 完整性基线与可回滚快照。无需 API key、无外部调用、本地运行（README 自称中位延迟 62 µs）。附带 AMSB 基准工具 amg-bench 可对其他记忆系统打分。以 PyPI 包形式提供，含 LangChain 中间件包。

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

- 对 Agent 记忆写入做检测器管线+YAML 策略的运行时筛查
- 为 LangChain 提供 GuardedChatMessageHistory 与 MemoryGuardMiddleware 集成包
- 提供 OpenAI Agents SDK、AutoGen、mem0、CrewAI 的接入示例
- 附带 amg-bench 基准，可对任意实现三方法适配器的记忆系统评级

## 适用场景

- 为持久化记忆的 Agent 加上写入口的投毒防护
- 用 YAML 策略控制记忆键的读写与隔离动作
- 用 amg-bench 给自家记忆系统做韧性评分

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 
> L19:  pip install agent-memory-guard

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 209 --> 223
    line [210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-23 210 → 2026-12-22 222（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `44acaacabdd6` · [字段定义](../../DATASET.md)*
