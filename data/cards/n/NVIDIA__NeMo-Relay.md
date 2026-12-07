# NVIDIA/NeMo-Relay

⭐ 279 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/NVIDIA/NeMo-Relay) · [官网](https://docs.nvidia.com/nemo/relay) · 组织维护

**为 agent 的模型与工具调用提供观测、控制与中间件的运行时库**

NVIDIA NeMo Relay 是一个多语言库与运行时，包裹 agent 的模型与工具调用以实现观测、控制与调优，无需重写既有 agent 栈。核心机制包括 Scopes 层级执行历史、生命周期事件、middleware/guardrail、插件配置，以及通过 ATOF/ATIF/OpenTelemetry/OpenInference 导出事件。支持通过 CLI 接入 Codex 与 Claude Code 等编码 agent，提供 Python/Node.js/Rust SDK 与 LangChain/LangGraph/Deep Agents/Google ADK 集成，并可部署为本地或远程 daemon 共享服务。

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

- Python、Node.js、Rust 三个官方 SDK，Rust 为运行时行为基准
- 单一事件流导出 ATOF/ATIF/OpenTelemetry/OpenInference
- 中间件在调用点执行 guardrail、PII 脱敏与策略控制
- CLI 网关捕获编码 agent 的 provider 流量，无需改应用代码

## 适用场景

- 在本机观测 Codex 或 Claude Code 的模型与工具调用轨迹
- 用 trace 证据评估 agent harness 的改动效果
- 为自有应用的 LLM/工具调用加入策略与脱敏
- 以 daemon 形式为多用户提供统一受管入口

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: NVIDIA NeMo Relay is a library that wraps your agents' model and
> L216: **Relay is not a dashboard.** Arize Phoenix, CoreWeave Weights & Biases, Langfuse, LangSmith, and other observabil
> L257: Python, Node.js, and Rust are supported SDKs; Rust is the source of truth for

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Relay 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 200 --> 287
    line [207, 238, 241, 243, 245, 247, 249, 252, 253, 254, 255, 256, 257, 260, 261, 262, 264, 266, 268, 273, 276, 279, 280, 279]
```

2026-11-07 207 → 2026-12-07 279（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `384b3501ccd2` · [字段定义](../../DATASET.md)*
