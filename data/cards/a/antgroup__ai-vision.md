# antgroup/ai-vision

⭐ 79 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/antgroup/ai-vision) · [官网](https://antgroup.github.io/ai-vision/) · 组织维护 · 中文 README

**自托管 AI agent 观测与诊断平台：追踪会话、模型用量与记忆**

蚂蚁集团与 OceanBase 联合开发的开源自托管平台，基于 OpenTelemetry 采集 agent 运行痕迹，支持按会话检索 trace、检查工具调用与记忆检索、对比两次运行的差异，并提供规则检查、计划诊断与 Quality Board 来发现反复出现的问题和验证修复。兼容 Langfuse SDK，提供 Codex、Claude Code、OpenClaw 等应用的采集插件，隐私模式可在本机过滤提示词与响应。个人部署为单容器 All-in-One，团队部署用 Docker/Kubernetes 与 OceanBase CE。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenTelemetry 追踪 agent 会话、工具调用、记忆与决策
- Langfuse SDK 兼容，可复用现有接入
- 规则检查与计划诊断（含可选 OpenShell 沙箱运行 pytest）
- 隐私采集模式在本机过滤提示词、响应与工具输入输出

## 适用场景

- 排查 agent 运行为何变慢或失败，对比多次运行的差异
- 监控 agent 的 token 用量与成本
- 对 agent 的失败工具调用做定期诊断并验证修复

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics.
> L39: - **See the run**. Find the trace you need, narrow down long runs, and check token usage and cost.
> L77: 1. **Try a rule, then schedule it.** Run built-in checks on a few traces to spot failed tool calls, repeated calls,

## 星数曲线

```mermaid
xychart-beta
    title "antgroup/ai-vision 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 86
    line [5, 7, 24, 25, 26, 27, 28, 29, 40, 55, 58, 59, 60, 63, 65, 66, 68, 70, 71, 72, 73, 79]
```

2026-11-25 5 → 2026-12-23 79（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7f9931fea779` · [字段定义](../../DATASET.md)*
