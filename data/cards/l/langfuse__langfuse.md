# langfuse/langfuse

⭐ 38,284 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/langfuse/langfuse) · [官网](https://langfuse.com) · 组织维护

**面向 AI 工程团队的 LLM 可观测、评测与网关平台**

开源 AI 工程平台，核心功能包括：基于 OpenTelemetry 的可观测性（追踪 LLM 调用、检索、agent 动作等）、Prompt 版本管理与 Playground、技能版本管理、多种评测方式（LLM-as-a-judge、代码评测、用户反馈、人工标注）、AI Gateway（统一接入各模型供应商并记录每笔调用的花费）、指标仪表盘与告警。提供 Python/JS SDK、CLI、MCP 服务，可通过 Langfuse Cloud 使用或以 Docker Compose/Kubernetes/Helm 自托管。MIT 许可，公司由 Y Combinator W23 孵化、2026 年 1 月起隶属 ClickHouse。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 100,221 位贡献者
- 涨星:近 1 天 **+65**(自 20261016 起算)
- 安装:pypi 包 `langfuse` 月下载 23,563,200
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 基于 OpenTelemetry 的 LLM/agent 追踪与调试
- Prompt 版本管理与 LLM Playground 迭代
- AI Gateway：统一端点、集中管理供应商密钥与花费追踪
- 支持 LLM-as-a-judge、数据集与实验等评测工作流

## 适用场景

- 对生产环境的 LLM/agent 调用做追踪、成本统计与质量监控
- 集中管理和迭代 Prompt 并通过 Playground 测试
- 在部署前用数据集和实验构建测试基准
- 通过 AI Gateway 统一接入多个模型供应商并按用户/密钥追踪花费

## 场景标签

`模型网关` `提示工程` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L49: Langfuse is an **open source AI engineering platform** for **agent evals and observability**. It is one open platfo
> L64: - AI Observability: Instrument your app and start ingesting traces to Langfuse, thereby tracking LLM calls and othe
> L74: - AI Gateway (beta) gives your organization one endpoint for calls to your model providers. Keep provider credentia

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 37046 --> 38396
    line [37158, 37265, 37315, 37364, 37398, 37428, 37453, 37505, 37557, 37603, 37641, 37677, 37705, 37727, 37765, 37850, 37895, 37928, 37953, 37983, 38027, 38109, 38174, 38221, 38243, 38284, 38284]
```

2026-11-08 37,158 → 2026-12-08 38,284（+1,126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `62363e5d025b` · [字段定义](../../DATASET.md)*
