# ranajahanzaib/local-agent-reliability

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ranajahanzaib/local-agent-reliability) · 个人维护

**评估本地 LLM 工具调用可靠性的工具包（仪表盘+FastAPI+CLI）**

AgentBench 是一套本地优先的工具调用可靠性评估工具：Next.js 仪表盘（当前展示合成演示数据）、FastAPI 本地控制服务、以及通过 llama-server 对本地 GGUF 模型执行自定义 JSONL 任务的 CLI runner。对模型生成的工具调用按 JSON Schema 精确打分且不执行调用，输出带 SHA-256 校验的可复现工件；提供 Wilson 置信区间的策略阈值评估。README 明确说明不含真实基准结果，BFCL 官方评估、持久化运行存储与更多运行时适配器尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自定义 JSONL runner 经本地 llama-server 顺序推理评估 GGUF 模型
- 工具调用按 JSON Schema 参数精确打分，从不执行调用
- 带 checksums.sha256 校验清单的可复现运行工件
- 本地硬件与推理运行时（llama.cpp、MLX-LM、ONNX Runtime GenAI）发现

## 适用场景

- 离线评估本地 GGUF 模型的工具调用可靠性
- 按策略阈值与 Wilson 置信区间评估可靠性证据
- 巡检本地硬件与可用的推理运行时

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: AgentBench is a local-first toolkit for evaluating tool-calling reliability in language models. It combines a Next.j
> L12: - **FastAPI service & CLI (`apps/api/agentbench`)**: Local hardware/runtime discovery, experiment matrix validation
> L13: - **Custom JSONL runner (`llama.cpp`)**: Sequential inference through a local `llama-server` process with determini

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/local-agent-reliability 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `157401129738` · [字段定义](../../DATASET.md)*
