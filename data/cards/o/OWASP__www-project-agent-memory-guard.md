# OWASP/www-project-agent-memory-guard

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**给 AI agent 记忆投毒提供运行时防护的安全库**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的参考实现：位于 agent 与其记忆存储之间，通过检测器流水线与 YAML 声明式策略筛查每次记忆写入，动作支持 allow/redact/quarantine/block；内置提示注入、敏感数据泄漏、受保护键篡改、尺寸异常与自我强化循环检测，SHA-256 基线校验完整性，每次决策输出结构化 SecurityEvent 供取证与回滚。以 Python 库形式发布，pip 安装，本地运行无需 API key 与网络调用，提供 LangChain/OpenAI Agents/AutoGen/mem0/CrewAI 集成示例及独立基准 amg-bench。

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

- 运行时拦截记忆投毒，含上下文重置后仍存活的攻击
- YAML 策略映射四种处置动作：allow/redact/quarantine/block
- 内置检测器覆盖提示注入、PII 泄漏、受保护键篡改、自我强化循环
- 附 AMSB 基准（amg-bench）可对任意记忆系统打分评级

## 适用场景

- 给生产环境的 agent 记忆层加装投毒防护中间件
- 按 NIST AI RMF / EU AI Act 做合规映射时落地记忆安全控制
- 用 amg-bench 给自家记忆系统做韧性评级
- SIEM 中按 source_class 来源分级做安全事件关联

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 203 --> 222
    line [204, 205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 221]
```

2026-11-18 204 → 2026-12-17 221（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3f32bd6e0b4` · [字段定义](../../DATASET.md)*
