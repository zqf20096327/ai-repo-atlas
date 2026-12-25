# traccia-ai/traccia-py

⭐ 570 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/traccia-ai/traccia-py) · [官网](https://traccia.ai/) · 组织维护

**AI agent 控制面 SDK：追踪、评测与调用前策略拦截**

基于 OpenTelemetry 的 Python SDK，为 LLM agent 提供四类能力：观察（自动为 OpenAI/Anthropic/Gemini/Groq 调用打 span，记录 token 与成本）、评测（evaluate() 在数据集上打分，CI 中按质量/成本/延迟阈值阻断）、提示词版本管理（registry + production 标签）、治理（@govern 在 LLM/工具调用执行前检查策略，支持 Spend Cap、Loop Cap、退款护栏、高危工具拦截等，策略存于服务端可热更）。无账户可本地追踪与评测；运行时策略、持久化实验需注册账户，部分功能限付费计划。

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

- @govern 在调用执行前做策略检查，支持 Observe/Warn/Block 三种模式
- 自动 patch OpenAI/Anthropic/Gemini/Groq SDK，span 记录 token 与成本
- 不可改代码的 agent 可指向 Traccia Gateway（改 base URL）按模型调用拦截
- CI 中 traccia eval 按质量、成本、延迟阈值使任务失败

## 适用场景

- 给 agent 设消费上限与循环上限，超限自动阻断调用
- 在 CI 中对 agent 输出做回归评测，质量下滑时阻断合并
- 保留 EU AI Act / HIPAA 合规证据
- 为不可改代码的 agent（如 n8n 工作流）加模型调用管控

## 场景标签

`提示工程` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The AI agent control plane. Observe, evaluate, govern and prove what your agents do.**
> L5: An open-source Python SDK for tracing, evaluations, prompt management, and runtime governance, built on OpenTelemetr
> L17: - **Govern.** Check each LLM and tool call before it runs: stop an agent that overspends, loops or calls the wrong 

## 星数曲线

```mermaid
xychart-beta
    title "traccia-ai/traccia-py 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 90 --> 618
    line [134, 136, 146, 148, 450, 525, 559, 568, 574, 567, 568, 567, 568, 570, 570]
```

2026-11-26 134 → 2026-12-25 570（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fc175b2a483f` · [字段定义](../../DATASET.md)*
