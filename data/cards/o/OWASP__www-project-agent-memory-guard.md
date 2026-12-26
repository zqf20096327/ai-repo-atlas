# OWASP/www-project-agent-memory-guard

⭐ 222 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**AI agent 记忆投毒的运行时防护库（OWASP ASI06 参考实现）**

OWASP 官方 Lab 项目，针对 ASI06 记忆与上下文投毒：位于 agent 与其记忆存储之间，对每次读写经过检测器与声明式 YAML 策略流水线，支持 allow/redact/quarantine/block 四种动作。内置提示注入、敏感数据泄漏、受保护键篡改、尺寸异常与自我强化环检测，提供 SHA-256 基线完整性校验、SecurityEvent 取证与快照回滚。无 API key、无外部调用，本地运行。附 55 案例基准与框架无关的 AMSB 评分工具 amg-bench。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 agent 记忆每次写操作做检测器+策略流水线筛查，攻击可在上下文重置后仍被捕获
- 内置提示注入、PII 泄漏、受保护键篡改、尺寸异常、自我强化五类检测器
- 无 API key、无外部调用，本地运行（自称中位延迟 62 µs）
- 提供 LangChain 中间件及 OpenAI Agents/AutoGen/mem0/CrewAI 适配，另附 amg-bench 评分工具

## 适用场景

- 给持久化记忆的 LLM agent 加一层内存投毒防护
- 按 OWASP ASI06 要求加固生产环境的 agent 记忆栈
- 用 amg-bench 给自有记忆系统做抗投毒评分
- 通过 SecurityEvent 与 OpenTelemetry 导出做安全审计与 SIEM 关联

## 场景标签

`网络安全` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L145: - **Integrity** — SHA-256 baselines flag out-of-band tampering with immutable keys.
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 213 --> 223
    line [214, 215, 214, 216, 219, 220, 221, 222, 222]
```

2026-11-27 214 → 2026-12-26 222（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `afeb1fcb9d5e` · [字段定义](../../DATASET.md)*
