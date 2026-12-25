# anhermon/awesome-agent-observability

⭐ 69 · Python · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**给构建/运行 AI agent 的工程师：追踪与评测工具清单**

一份面向构建与运行 AI agent 的工程师的策展清单，收录 LLM 应用与 agent 的追踪、评测、护栏工具与标准，覆盖 OpenTelemetry GenAI 语义约定、追踪平台、编码 agent 遥测、评测框架、agent/harness 基准、MCP 服务器测试与护栏。条目按收录要求过滤（存活、维护中、至少 8 周），新条目经实机运行验证，命令与输出存于 evidence/ 目录，并有每周任务复查仓库存活状态。附使用场景索引表与可直接执行的 Recipes 模式。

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

- 按使用场景组织的起点索引表（追踪/评分/红队/MCP 测试等）
- 条目收录前经实机运行验证，命令与输出存于 evidence/
- 每周任务自动复查条目仓库是否存活、归档、有近期提交
- 提供 LiteLLM 网关追踪 CLI harness 等可执行 Recipes

## 适用场景

- 为自建的 LLM/agent 应用选择追踪与遥测方案
- 用 LLM 评分或确定性检查给模型输出打分
- 对 MCP 服务器做一致性测试与安全扫描
- 给应用或 agent 做红队测试

## 场景标签

`LLM 可观测性` `模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L1: # Awesome Agent Observability Awesome
> L3: > Tools, standards, and benchmarks for tracing and evaluating AI products (LLM apps, agents, coding-agent harnesses,
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 65 --> 71
    line [66, 67, 69, 70, 69, 69]
```

2026-11-26 66 → 2026-12-25 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9c87239f448f` · [字段定义](../../DATASET.md)*
