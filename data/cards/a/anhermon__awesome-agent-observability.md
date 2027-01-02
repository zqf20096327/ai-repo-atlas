# anhermon/awesome-agent-observability

⭐ 69 · Python · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**为构建/运行 AI agent 的工程师整理的可观测与评测工具清单**

面向构建或运行 AI agent 的工程师的策展清单，覆盖追踪、评测、LLM 评审、guardrails、OpenTelemetry GenAI 约定与 MCP 测试等工具。收录标准：项目须仍在维护且至少 8 周历史，多数条目经作者实机安装运行并有 evidence 记录，每周任务复查仓库存活状态。含按目标场景索引的入门表、可复用配方（如经 LiteLLM 网关追踪 CLI harness、无 Docker 跑 harness 评测）与平台对比表格。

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

- 条目经作者实际安装或运行验证，命令与输出存于 evidence/ 目录
- 按 15 种目标场景（追踪、评测、MCP 测试、红队等）给出起点索引
- 覆盖 OTel GenAI 语义约定、追踪平台对比表（许可/自托管/OTLP 等列）
- 提供 Recipes 章节：网关追踪 CLI harness、经代理跑 MCP Conformance 等模式

## 适用场景

- 为自建的 agent 应用选择追踪与评测工具栈
- 查看各 LLM 可观测平台的自托管与 OTel 兼容情况
- 为 agent 或 MCP server 找评测与安全测试工具
- 追踪编码 agent 的 token 用量与成本

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > Tools, standards, and benchmarks for tracing and evaluating AI products (LLM apps, agents, coding-agent harnesses,
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22", "2027-01-02"]
    y-axis "stars" 65 --> 71
    line [66, 67, 69, 70, 69, 69]
```

2026-12-04 66 → 2027-01-02 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `75d3377d0ca4` · [字段定义](../../DATASET.md)*
