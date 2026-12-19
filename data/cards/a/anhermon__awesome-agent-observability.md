# anhermon/awesome-agent-observability

⭐ 70 · Python · CC0-1.0 · 推送 2026-12-19 · [GitHub](https://github.com/anhermon/awesome-agent-observability) · [官网](https://anhermon.dev/awesome-agent-observability/) · 个人维护

**LLM 与 AI Agent 可观测/评测工具的策展清单**

面向构建或运行 AI Agent 的工程师，收录追踪、评测、LLM-as-judge、护栏、OpenTelemetry GenAI、MCP 测试等工具与标准。按标准与插桩、追踪平台、追踪后端、编码 Agent 遥测、评测框架、基准等章节组织，附按需求场景查找的起点表与实操 Recipes。收录条件：项目存活、在维护、至少 8 周，多数条目经实际安装运行并留存证据，每周任务复查仓库状态。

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

- 覆盖 OTel GenAI 语义约定、追踪平台对比表（许可/自托管/OTLP ingest/evals）
- 每条目经实装验证，命令与输出存于 evidence/，每周自动复查仓库状态
- 含 MCP 追踪上下文（SEP-414）、一致性测试与安全扫描工具
- 提供 CLI Agent 经 LiteLLM 网关接入 OTel Collector 的 Recipes

## 适用场景

- 为自建的 LLM/Agent 应用选择追踪与评测平台
- 查看编码 Agent（Claude Code 等）的用量与成本
- 用 LLM judge 或确定性方法给模型输出打分
- 测试与红队攻击 MCP 服务器和 Agent 工具调用路径

## 场景标签

`精选清单` `LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Awesome Agent Observability Awesome
> L5: For engineers who build or run AI agents and need to see what a run did, what it cost, and whether it was right. It 

## 星数曲线

```mermaid
xychart-beta
    title "anhermon/awesome-agent-observability 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 64 --> 71
    line [65, 66, 67, 69, 70, 70]
```

2026-11-20 65 → 2026-12-19 70（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b4f270809b05` · [字段定义](../../DATASET.md)*
