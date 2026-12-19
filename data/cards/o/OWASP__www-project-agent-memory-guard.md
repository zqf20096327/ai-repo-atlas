# OWASP/www-project-agent-memory-guard

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/OWASP/www-project-agent-memory-guard) · [官网](https://owasp.org/projects/agent-memory-guard) · 组织维护

**为 AI agent 记忆投毒提供运行时防护的安全中间件**

OWASP 官方 Lab 项目，针对 ASI06（记忆与上下文投毒）的参考实现：在 agent 与其记忆存储之间拦截每次写入，经检测器管线（提示注入、密钥/PII 泄露、受保护键篡改、尺寸异常、自我强化循环）与 YAML 策略执行 allow/redact/quarantine/block 动作，支持 SHA-256 完整性基线、SecurityEvent 取证与快照回滚。纯本地运行，无需 API key。提供 LangChain 中间件及 OpenAI Agents、AutoGen、mem0、CrewAI 适配，附带 amg-bench 记忆系统基准评分工具。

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

- 运行时拦截记忆写入，检测可跨上下文重置存活的投毒攻击
- 四类内置检测器 + YAML 声明式策略（allow/redact/quarantine/block）
- source_class 来源分级、自我强化冷却、retire_if 谓词退休与回滚
- amg-bench 基准可对 mem0/Letta/Zep 等任意记忆系统打韧性分

## 适用场景

- 为 LangChain/OpenAI Agents 等框架的 agent 加装记忆投毒防护
- 对自研记忆栈做 AMSB 韧性评分与加固
- 通过 SecurityEvent 与 OpenTelemetry 导出对接 SIEM 审计
- 映射 NIST AI RMF 与 EU AI Act 合规要求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L83: Agent Memory Guard sits between the agent and its memory store, screening every operation through a pipeline of det
> L149: - **Drop-in middleware** — ships with `GuardedChatMessageHistory` for LangChain; framework-agnostic `MemoryStore` 

## 星数曲线

```mermaid
xychart-beta
    title "OWASP/www-project-agent-memory-guard 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 205 --> 222
    line [206, 208, 209, 210, 211, 212, 214, 215, 214, 216, 219, 220, 221, 221]
```

2026-11-20 206 → 2026-12-19 221（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `180424336eb8` · [字段定义](../../DATASET.md)*
