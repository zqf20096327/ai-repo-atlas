# anhermon/awesome-agent-observability

⭐ 70 · Python · CC0-1.0 · 推送 2026-12-11 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**面向 agent 工程师的 LLM 可观测性与评测工具策展清单**

一份收录 LLM 与 AI agent 可观测性、追踪与评测工具的策展清单，覆盖 OpenTelemetry GenAI 语义约定、追踪平台、coding-agent 遥测、评测框架、agent/harness 基准、MCP 服务器测试与 guardrails。条目按收录标准筛选（活跃、维护中、至少 8 周历史），多数条目经本地模型或 mock 后端实际运行验证，命令与输出存于 evidence/ 目录，并设有每周自动复查仓库存续的作业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条目经本地运行验证，命令与输出存于 evidence/
- 每周作业自动复查各仓库是否存续、未归档、有近期提交
- 对比表逐项核实各追踪平台的自托管与 OTel GenAI 约定支持
- 提供 LiteLLM 网关追踪等可直接复用的 Recipes

## 适用场景

- 为自己的 agent 应用挑选追踪与评测工具
- 给 coding-agent CLI 配置用量与成本遥测
- 测试 MCP 服务器的合规性与安全性
- 对应用或 agent 做红队测试时选工具

## 场景标签

`LLM 可观测性` `模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L1: # Awesome Agent Observability Awesome
> L3: > Tools, standards, and benchmarks for tracing and evaluating AI products (LLM apps, agents, coding-agent harnesses,
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-20", "2026-11-22", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 62 --> 71
    line [63, 64, 65, 66, 67, 69, 70, 70]
```

2026-11-13 63 → 2026-12-12 70（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3baa407d076e` · [字段定义](../../DATASET.md)*
