# rhesis-ai/rhesis

⭐ 413 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/rhesis-ai/rhesis) · [官网](https://www.rhesis.ai/) · 组织维护

**面向 AI agent 团队的测试、仿真与追踪协作平台**

开源的 agent 开发协作层：通过 SDK 连接器（出站 WebSocket，无需公网 URL）或 REST 端点接入被测 agent，领域专家在浏览器 UI 的 playground 中与 agent 对话、将对话转为测试集、多轮仿真并给出结构化 pass/fail 反馈；反馈经 SDK、REST API 或 MCP 客户端回流到开发与 CI，沉淀为每次变更自动运行的指标。支持 OpenTelemetry 生产追踪（延迟/token/成本）、需求覆盖统计与实验对比。提供 Cloud、本地 Docker、Docker Compose、Kubernetes Helm 与 GCP Terraform 部署方式；企业功能在 ee/ 目录单独维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK 连接器经出站 WebSocket 接入 agent，无需公网 URL，可留在笔记本或 VPC 内
- 领域专家无代码 UI：playground 对话、多轮仿真（Penelope）、对抗探测（Polyphemus 与 garak）
- OpenTelemetry 追踪并自动插桩 LangChain、LangGraph、Pydantic AI、OpenAI Agents SDK 等
- MCP 客户端（Cursor、Claude Code）可通过 skills CLI 操作测试集与运行结果

## 适用场景

- 让领域专家对 agent 回答逐条评审并沉淀为测试集
- 把反复出现的人工反馈固化为每次变更自动运行的 eval
- 对比不同模型、prompt 或检索改动的质量与成本
- 在 CI 中按同一套测试把关 agent 发布

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L35:  The open-source collaboration layer for teams building AI agents.
> L100: - **Production tracing**: OpenTelemetry traces with latency, tokens, and cost. Auto-instrumentation for LangChain,
> L162: Rhesis needs a way to invoke the agent under test. Two ways to do it: we recommend the SDK

## 星数曲线

```mermaid
xychart-beta
    title "rhesis-ai/rhesis 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 406 --> 414
    line [408, 407, 408, 409, 410, 411, 412, 413, 413]
```

2026-12-04 408 → 2027-01-02 413（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `56a4eb801328` · [字段定义](../../DATASET.md)*
