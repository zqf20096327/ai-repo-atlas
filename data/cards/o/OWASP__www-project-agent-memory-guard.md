# OWASP/www-project-agent-memory-guard

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**为 AI agent 记忆提供运行时防投毒防护的安全库**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的参考实现：位于 agent 与记忆存储之间，通过检测器管线与声明式 YAML 策略筛查每次记忆写入操作，输出 allow/redact/quarantine/block 四种动作。内置提示注入、敏感数据泄漏、受保护键篡改、尺寸异常与自我强化循环检测，SHA-256 基线校验完整性，每次决策生成结构化 SecurityEvent 供 SIEM 关联。无需 API key、无外部调用、本地运行，中位延迟 62 µs。提供 LangChain 中间件与 OpenAI Agents/AutoGen/mem0/CrewAI 集成示例，附带 amg-bench 基准工具。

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

- 运行时拦截记忆投毒，包括上下文重置后仍存活的延迟激活攻击
- 声明式 YAML 策略映射到 allow/redact/quarantine/block 动作
- source_class 来源追溯与 OpenTelemetry 导出、快照回滚
- 框架无关的 MemoryStore 协议与三方法适配器基准（amg-bench）

## 适用场景

- 给持久化记忆的 agent 加一层记忆写入防护
- 按团队策略保护 system/identity 等受保护键不被覆盖
- 用 amg-bench 给自有记忆系统打弹性评分
- 满足 NIST AI RMF / EU AI Act 相关控制映射要求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 204 --> 222
    line [205, 206, 208, 209, 210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 221]
```

2026-11-19 205 → 2026-12-18 221（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9f0f599a30a4` · [字段定义](../../DATASET.md)*
