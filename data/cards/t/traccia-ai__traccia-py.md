# traccia-ai/traccia-py

⭐ 568 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/traccia-ai/traccia-py) · [官网](https://traccia.ai/) · 组织维护

**给 AI agent 提供 tracing、评测与运行时策略管控的 SDK**

基于 OpenTelemetry 的 Python SDK，功能覆盖四块：用 `init()`/`@observe` 追踪 OpenAI、Anthropic、Gemini、Groq 调用并记录 token 与成本，可导出到任意 OTLP 后端；`evaluate()` 在本地数据集上评分并可在 CI 中按质量/成本/延迟阈值拦截；`load_prompt` 提供带版本与 production 标签的提示词注册表；`@govern` 在调用前执行 Spend Cap、Loop Cap、Refund Guard、幂等与高风险工具拦截等策略。无法改代码的 agent 可改 base URL 接入 Traccia Gateway，仅检查模型调用。运行时策略与免费档之外的功能需 Traccia 账号，Apache 2.0 许可。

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

- `@govern` 调用前策略检查：Spend Cap、Loop Cap、Refund Guard、幂等、高风险工具拦截，支持 Observe/Warn/Block 三模式
- `init()` 自动补丁 OpenAI/Anthropic/Gemini/Groq SDK，span 记录 token 与成本，支持任意 OTLP 后端
- `evaluate()` 本地评分，CI 中 `traccia eval` 按质量/成本/阈值拦截任务
- 不可改代码的 agent 可经 Traccia Gateway（改 base URL）接入，另支持 Claude Code/Cursor/Copilot 追踪

## 适用场景

- 给 agent 设置预算与循环上限，在超额调用发生前阻断
- 在 CI 里对 agent 回答评分，质量或成本不达标就拦截合并
- 将追踪导出到自建的 Jaeger/Grafana 观测栈
- 为 EU AI Act、HIPAA 留存 agent 运行证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The AI agent control plane. Observe, evaluate, govern and prove what your agents do.**
> L17: - **Govern.** Check each LLM and tool call before it runs: stop an agent that overspends, loops or calls the wrong 
> L131: - **Agent frameworks:** LangChain, CrewAI, OpenAI Agents SDK

## 星数曲线

```mermaid
xychart-beta
    title "traccia-ai/traccia-py 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 90 --> 618
    line [134, 136, 146, 148, 450, 525, 559, 568, 574, 567, 568, 567, 568]
```

2026-11-24 134 → 2026-12-23 568（+434）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `68dcec0bc7f5` · [字段定义](../../DATASET.md)*
