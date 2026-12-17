# omnirexflora-labs/omnicoreagent

⭐ 254 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 组织维护

**Python 智能体运行时：策略管控、崩溃可续、全程留痕**

OmniCoreAgent 是面向 Python 的智能体运行时，围绕模型提供 harness（工具、上下文、记忆、工作区、子智能体）及运行真实任务所需的管控层：每个动作前的策略门（allow/ask/deny）、沙箱执行边界、美元/令牌预算、崩溃后从检查点恢复且不重复执行副作用、每步可读 trace 并导出至 OTLP/LangSmith/Opik/JSONL。可通过 Python、CLI（含 Harbor 基准与无头运行）或 OmniServe HTTP 服务使用。要求 Python 3.12–3.14。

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

- 每个动作前策略门控（allow/ask/deny）与人工审批暂停
- 运行崩溃后从检查点恢复，非幂等调用不静默重做
- 每次运行生成完整 trace，可导出 OTLP/LangSmith/Opik/JSONL
- 沙箱执行（Docker/E2B/Modal/Daytona/Vercel 等）与预算控制

## 适用场景

- 让智能体执行退款、修测试等真实操作并保留人工审批环节
- CI 中无头运行智能体任务并产出可审计轨迹
- 把智能体部署为后台定时/事件驱动任务并控制花费
- 在 Terminal-Bench/Harbor 上对智能体做可复现评测

## 场景标签

`多智能体` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: OmniCoreAgent is an **agent runtime** for Python. It includes the **harness**,
> L31: of every step. You use it from Python, from the command line, or as an HTTP
> L38: |**Control**|decided before every action|a policy (allow, ask a person, or refuse), approvals, budgets, a sandbox t

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-12-17"]
    y-axis "stars" 252 --> 255
    line [254, 253, 254, 254]
```

2026-11-18 254 → 2026-12-17 254（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `08504ea35db9` · [字段定义](../../DATASET.md)*
