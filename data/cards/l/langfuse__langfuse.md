# langfuse/langfuse

⭐ 38,984 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/langfuse/langfuse) · [官网](https://langfuse.com) · 组织维护 · 中文 README

**面向 AI 工程团队的 LLM 可观测、评测与网关平台**

开源 AI 工程平台，功能包括：基于 OpenTelemetry 的追踪（LLM 调用、检索、agent 动作）、提示词版本管理与 Playground、SKILL.md 技能管理、评测（LLM-as-a-judge、用户反馈、数据集与实验）、AI 网关（统一端点、集中管理密钥与支出）、指标看板与告警。提供 Python/JS SDK、OpenAPI、CLI 与 MCP 服务。可云端使用或自托管（Docker Compose、Kubernetes Helm、Terraform）。面向构建和运维 AI 应用/agent 的工程团队。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 100,221 位贡献者
- 涨星:近 1 天 **+65**(自 20261016 起算)
- 安装:pypi 包 `langfuse` 月下载 23,563,200
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 基于 OpenTelemetry 的 LLM/agent 追踪与调试
- 提示词与技能（SKILL.md）的版本管理
- AI Gateway 统一端点、集中管理密钥与按用户/模型计费追踪
- 评测支持 LLM-as-a-judge、数据集与实验

## 适用场景

- 追踪并调试生产环境中的 LLM 应用与 agent 日志
- 集中管理和版本化提示词与 agent 技能
- 按用户/密钥/模型追踪 AI 成本与用量
- 部署前用数据集与实验跑基准测试

## 场景标签

`模型网关` `提示工程` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L49: Langfuse is an **open source AI engineering platform** for **agent evals and observability**. It is one open platfo
> L74: - AI Gateway gives your organization one endpoint for calls to your model providers. Keep provider credentials in o
> L118: Langfuse is built on OpenTelemetry, so any OpenTelemetry-instrumented application, framework, or collector can sen

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 37644 --> 39105
    line [37765, 37850, 37895, 37928, 37953, 37983, 38027, 38109, 38174, 38221, 38243, 38284, 38339, 38435, 38493, 38519, 38531, 38563, 38628, 38671, 38763, 38804, 38827, 38853, 38891, 38939, 38984]
```

2026-11-25 37,765 → 2026-12-24 38,984（+1,219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e69af7a276ea` · [字段定义](../../DATASET.md)*
