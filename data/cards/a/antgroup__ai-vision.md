# antgroup/ai-vision

⭐ 97 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/antgroup/ai-vision) · [官网](https://antgroup.github.io/ai-vision/) · 组织维护 · 中文 README

**自托管的 AI agent 观测与诊断平台**

蚂蚁集团开源的 agent 观测平台：通过 OpenTelemetry 与 Langfuse 兼容 SDK 收集 trace，支持按 agent/时长/token 过滤与调用树展开、会话逐轮回放、MCP/Skill/记忆/决策视图、token 用量与成本估算，并可调度规则检查追踪 BadCase、验证修复。个人版 All-in-One 单容器部署，团队版用 Docker/Kubernetes 配 OceanBase CE。提供内置 demo，无需配置模型即可试用。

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

- Langfuse SDK 兼容，已埋点应用可直接接入
- trace 对比、调用树、会话逐轮定位等诊断视图
- 可调度的规则检查与 Quality Board 追踪 BadCase
- Privacy 收集模式过滤提示词与工具输入输出

## 适用场景

- 排查 agent 运行变慢、重试或 token 消耗上涨的原因
- 对比两次同任务运行的 trace 找出行为差异
- 团队共享 agent 观测数据并做诊断与修复验证

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics.
> L13:  Langfuse SDK compatibility
> L92: - **Work out why an agent took an extra step.** Both support MCP and Skill tracing. Ant AI Vision’s behavior views 

## 星数曲线

```mermaid
xychart-beta
    title "antgroup/ai-vision 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 106
    line [5, 7, 24, 25, 26, 27, 28, 29, 40, 55, 58, 59, 60, 63, 65, 66, 68, 70, 71, 72, 73, 79, 97]
```

2026-11-25 5 → 2026-12-24 97（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5739c0c66947` · [字段定义](../../DATASET.md)*
