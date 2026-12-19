# NVIDIA/NeMo-Relay

⭐ 289 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/NeMo-Relay) · [官网](https://docs.nvidia.com/nemo/relay) · 组织维护

**为 agent 的模型与工具调用提供观测、控制与优化的运行时库**

NVIDIA NeMo Relay 是一个以 Rust 为核心实现的 agent 运行时与多语言 SDK（Python/Node.js/Rust），包装 agent 的模型调用与工具调用，提供作用域管理、生命周期事件、中间件与插件机制，输出 ATOF/ATIF/OpenTelemetry/OpenInference 格式的事件流。可通过 CLI 直接连接受支持的编码代理（Claude Code、Codex、Hermes Agent、OpenClaw），也可经 SDK 直接插桩应用，或通过公开 API 集成 LangChain、LangGraph 等框架。CLI 提供预编译安装脚本，Python/Node/Rust 包发布于 PyPI/npm/Crates.io。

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

- 三种接入方式：CLI 网关连接编码代理、SDK 直接插桩、框架公开 API 集成
- 统一事件流导出 ATOF、ATIF、OpenTelemetry、OpenInference 四种格式
- 中间件在调用点执行 guardrails、PII 脱敏、路由、重试等策略
- 插件化扩展：导出器、策略、缓存与提示缓存规划均可配置开启

## 适用场景

- 记录并检查本地编码代理会话的模型与工具调用轨迹
- 在不重写 agent 代码的情况下加入调用级 guardrails 与遥测脱敏
- 将 agent 运行轨迹导出到 OpenTelemetry 兼容后端做追踪分析
- 用 ATIF 轨迹对完成的 agent 运行做回放与评估

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L14: NVIDIA NeMo Relay is a library that wraps your agents' model and
> L161: |Observe Codex or Claude Code on your machine|Quick start for Codex or Claude Code|The Relay CLI connects to these
> L164: |Instrument LLM or tool calls your application owns|Python, Node.js, or Rust quick start|Direct SDK instrumentatio

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Relay 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 250 --> 292
    line [253, 254, 255, 256, 257, 260, 261, 262, 264, 266, 268, 273, 276, 279, 280, 279, 281, 283, 285, 287, 288, 289, 289]
```

2026-11-20 253 → 2026-12-19 289（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `34fac581dc48` · [字段定义](../../DATASET.md)*
