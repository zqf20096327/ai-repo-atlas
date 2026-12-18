# antgroup/ai-vision

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/antgroup/ai-vision) · [官网](https://antgroup.github.io/ai-vision/) · 组织维护 · 中文 README

**自托管的 AI Agent 可观测与诊断平台，追踪会话与工具调用**

蚂蚁集团可观测团队与 OceanBase 联合开发的自托管 Agent 可观测与诊断平台：通过 OpenTelemetry/兼容 Langfuse SDK 采集 trace，提供轨迹列表与过滤、调用树/时间线、token 用量与成本面板，以及 MCP、Skill、memory、决策视图；支持规则检查、定时诊断与 Quality Board 跟踪 BadCase。个人部署用 All-in-One 单容器，团队部署用 Docker/Kubernetes 配 OceanBase CE。诊断部分为 beta，可用性依赖集成方上报的数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 兼容 Langfuse SDK 采集 trace，支持 Codex/Claude Code/OpenClaw 的采集插件
- 轨迹对比、调用树、时间线与 token 用量/成本面板
- 内置规则检查与定时诊断，Quality Board 跟踪 BadCase
- All-in-One 单容器部署，内嵌 seekdb，压缩镜像约 200 MiB

## 适用场景

- 排查 Agent 运行为何变慢、哪些调用重试或消耗异常
- 追踪 Agent 检索了哪些 memory、调用了哪些工具
- 对失败工具调用设置定时规则检查并验证修复效果
- 团队空间内共享 Agent 可观测数据与诊断结论

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics.
> L13:  Langfuse SDK compatibility
> L100: **Already instrumented with Langfuse?** Reuse a supported SDK and send new traces to Ant AI Vision. See the integr

## 星数曲线

```mermaid
xychart-beta
    title "antgroup/ai-vision 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 74
    line [5, 7, 24, 25, 26, 27, 28, 29, 40, 55, 58, 59, 60, 63, 65, 66, 68]
```

2026-11-25 5 → 2026-12-18 68（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a7099b688e7d` · [字段定义](../../DATASET.md)*
