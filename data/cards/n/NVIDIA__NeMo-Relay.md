# NVIDIA/NeMo-Relay

⭐ 303 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/NeMo-Relay) · [官网](https://docs.nvidia.com/nemo/relay) · 组织维护

**为开发者包装 agent 的模型与工具调用，提供观测、控制与中间件运行时**

NeMo Relay 是一个库与 CLI 运行时，包装 agent 的模型与工具调用，使其可被观测、控制与调优，无需重写既有 agent 栈。核心机制包括 Scope 执行历史、生命周期事件、middleware（阻断/脱敏/重试/路由）、插件体系，以及捕获 provider 流量的 gateway。输出统一事件流，可导出为 ATOF、ATIF、OpenTelemetry、OpenInference 格式。提供 Python/Node.js/Rust SDK（Rust 为运行时行为的 source of truth），可直接插桩应用，也内置支持 Hermes Agent，并为 Claude Code、Codex 等 coding agent 提供 CLI 接入；限制包括 CLI 工具钩子不支持改写工具结果、绕过 gateway 的云端任务无法完整捕获 LLM 调用。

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

- 统一事件流导出 ATOF/ATIF/OpenTelemetry/OpenInference
- middleware 在调用点执行策略：阻断、脱敏、重试、路由
- gateway 捕获受支持 coding agent 的 provider 流量
- Python、Node.js、Rust 三种 SDK，支持插件扩展

## 适用场景

- 为本地 coding agent 会话记录模型与工具轨迹并在追踪工具中检查
- 在应用自有代码中对 LLM 与工具调用插入生命周期与中间件
- 导出轨迹到 OTLP 兼容后端或以 ATIF 格式做回放与评估
- 以共享 daemon 服务形式为多用户提供统一接入入口

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: NVIDIA NeMo Relay is a library that wraps your agents' model and
> L16: agent stack you already have.
> L226: - **Managed LLM and tool calls** apply the same lifecycle and middleware rules
> L248: |The call can be routed through Relay|**Managed execution**|Run middleware, then invoke the real function. Full ob

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Relay 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 270 --> 306
    line [273, 276, 279, 280, 279, 281, 283, 285, 287, 288, 289, 290, 291, 293, 295, 296, 297, 299, 302, 303]
```

2026-12-03 273 → 2027-01-01 303（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5c1043e42541` · [字段定义](../../DATASET.md)*
