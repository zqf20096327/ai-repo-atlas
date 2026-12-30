# anhermon/awesome-agent-observability

⭐ 69 · Python · CC0-1.0 · 推送 2026-12-28 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**面向构建/运行 AI agent 的工程师的可观测与评测工具清单**

一份策展清单，收录 LLM 与 AI agent 的追踪、评测、LLM-as-judge、guardrails、OpenTelemetry GenAI、MCP 测试等工具与标准，按标准与埋点、追踪平台、trace 后端、coding-agent 遥测等分区组织。每条注明项目功能与许可证；收录要求项目存活、有人维护、至少 8 周历史，多数条目经过上手运行，证据与命令存于 evidence/ 目录，并有每周任务复查仓库状态。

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

- 按使用场景给出起点索引（追踪、评分、MCP 测试、红队等）
- 追踪平台对比表：许可证、自托管、OTLP ingest、OTel GenAI 约定、内置评测
- 收录 Recipes 章节：经本地模型验证的组合用法（网关追踪、无 Docker 评测等）
- 每周任务复查各仓库是否存活、归档与近期提交

## 适用场景

- 为自建的 LLM/agent 应用挑选追踪与评测工具
- 了解 OpenTelemetry GenAI 语义约定与 MCP 追踪的现状
- 为 MCP server 选型一致性测试与安全扫描工具

## 场景标签

`LLM 可观测性` `模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3: > Tools, standards, and benchmarks for tracing and evaluating AI products (LLM apps, agents, coding-agent harnesses,
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-30"]
    y-axis "stars" 65 --> 71
    line [66, 67, 69, 70, 69, 69]
```

2026-12-01 66 → 2026-12-30 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e98c739b8670` · [字段定义](../../DATASET.md)*
