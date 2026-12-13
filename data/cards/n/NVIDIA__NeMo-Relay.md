# NVIDIA/NeMo-Relay

⭐ 285 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/NVIDIA/NeMo-Relay) · [官网](https://docs.nvidia.com/nemo/relay) · 组织维护

**为 agent 的模型与工具调用提供观测、控制与中间件的运行时库**

NVIDIA NeMo Relay 包装 agent 的模型与工具调用，不重写现有 agent 技术栈即可观测、控制和调优。核心机制包括 Scopes 层级执行历史、生命周期事件、中间件（拦截/清洗/路由/重试）、插件系统与统一事件流，可导出 ATOF、ATIF、OpenTelemetry、OpenInference 格式。提供 Python/Node.js/Rust SDK 与 CLI，可附加到 Claude Code、Codex、Hermes Agent、OpenClaw，或通过网关路由 provider 流量；另有本地/远程 daemon 部署模式。限制：CLI 集成的模型捕获需流量经过 Relay 网关，绕过的云任务部分或无法捕获。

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

- Python、Node.js、Rust 三种 SDK（Rust 为运行时行为的 source of truth）
- 统一事件流导出 ATOF/ATIF/OpenTelemetry/OpenInference 四种格式
- 中间件在调用点执行 guardrails 与导出前 PII 脱敏
- CLI 可直接附加 Claude Code/Codex 的 hooks 与 provider 流量，无需改应用代码

## 适用场景

- 记录本地 coding agent 会话并检查模型与工具调用轨迹
- 为自研应用的 LLM/工具调用加入生命周期与中间件管理
- 将 agent 事件导出到 OpenTelemetry 兼容后端做追踪
- 在团队内以共享 daemon 方式统一管理多个用户与 agent 的接入

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: NVIDIA NeMo Relay is a library that wraps your agents' model and
> L177: Relay connects agent activity through one shared runtime model for observation,
> L164: |Instrument LLM or tool calls your application owns|Python, Node.js, or Rust quick start|Direct SDK instrumentatio

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Relay 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 241 --> 289
    line [245, 247, 249, 252, 253, 254, 255, 256, 257, 260, 261, 262, 264, 266, 268, 273, 276, 279, 280, 279, 281, 283, 285, 285]
```

2026-11-14 245 → 2026-12-13 285（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b71f5960dd25` · [字段定义](../../DATASET.md)*
