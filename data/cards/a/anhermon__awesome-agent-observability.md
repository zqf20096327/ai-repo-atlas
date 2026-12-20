# anhermon/awesome-agent-observability

⭐ 70 · Python · CC0-1.0 · 推送 2026-12-19 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**面向 AI agent 工程师的观测与评测工具策展清单**

收录 LLM 与 AI agent 可观测性、追踪与评测相关的工具、标准与基准，覆盖 OpenTelemetry GenAI 语义约定、追踪平台、编码 agent 遥测、评测框架、MCP 服务器测试与 guardrails。每条目须满足仍在维护、至少 8 周历史，新增条目经实际运行验证后收录，命令与输出存于 evidence/ 目录；每周任务复查仓库存活状态。清单附 Recipes 章节，给出经本地模型验证的追踪与评测组合模式。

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

- 条目经实际运行验证，命令与输出存于 evidence/
- 每周自动复查各仓库是否存活、归档与最近提交
- 提供 Where to start 场景索引与 Recipes 实操模式
- 含追踪平台对比表（许可证/自托管/OTLP/评测）

## 适用场景

- 为自建 LLM/agent 应用选择追踪方案
- 查找对 agent 输出做 LLM 评分或确定性评分的工具
- 对编码 agent 做用量与成本遥测分析
- 测试与红队演练 MCP 服务器和 agent

## 场景标签

`精选清单` `LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > Tools, standards, and benchmarks for tracing and evaluating AI products (LLM apps, agents, coding-agent harnesses,
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 
> L7: Entries say what a project does, not what it markets, and carry its license where that is not plainly open source. P

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-20"]
    y-axis "stars" 64 --> 71
    line [65, 66, 67, 69, 70, 70]
```

2026-11-21 65 → 2026-12-20 70（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `054997075e5f` · [字段定义](../../DATASET.md)*
