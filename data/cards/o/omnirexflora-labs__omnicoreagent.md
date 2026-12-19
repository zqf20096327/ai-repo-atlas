# omnirexflora-labs/omnicoreagent

⭐ 255 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 组织维护

**Python agent 运行时：策略管控、崩溃可恢复、全程留痕**

面向 Python 开发者的 agent 运行时，围绕模型提供 harness（工具循环、MCP、记忆、子 agent）、治理层（每个动作前的 allow/ask/deny 策略、预算、沙箱）、持久化运行（暂停恢复、崩溃后从检查点继续、幂等防重复执行）与全程轨迹记录（导出至 OTLP/LangSmith/Opik/JSONL）。可通过 Python、CLI 或 OmniServe REST/SSE 服务器使用；支持 Harbor 基准测试运行。需 Python 3.12–3.14，LLM API key 由 model_config 指定的 provider 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个动作前置策略检查：allow、人工审批或拒绝
- 运行崩溃后从检查点恢复，非幂等调用不重复执行
- 每次运行生成完整可读轨迹，可导出 OTLP/LangSmith/Opik/JSONL
- 美元/Token/调用数/沙箱秒数多维度预算控制

## 适用场景

- 构建需要人工审批敏感操作的无人值守 agent
- 带预算与审计记录的后台任务 agent 服务
- 在 Terminal-Bench/Harbor 上运行 agent 评测
- 为评估或训练导出运行轨迹与训练记录

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L28: OmniCoreAgent is an **agent runtime** for Python. It includes the **harness**,
> L39: |**Control**|decided before every action|a policy (allow, ask a person, or refuse), approvals, budgets, a sandbox t
> L102: Works with OpenAI, Anthropic, Gemini, Groq, DeepSeek, Mistral, Azure,

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-18", "2026-12-19"]
    y-axis "stars" 252 --> 256
    line [253, 254, 255, 255]
```

2026-11-20 253 → 2026-12-19 255（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a97fc2e369e8` · [字段定义](../../DATASET.md)*
