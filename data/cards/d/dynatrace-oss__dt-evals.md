# dynatrace-oss/dt-evals

⭐ 53 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/dynatrace-oss/dt-evals) · 组织维护

**为 Dynatrace AI Observability 用户评估 LLM 应用与 Agent 的 CLI**

面向 Dynatrace 环境的端到端 LLM 评估工具：CLI 从环境中拉取 gen_ai.* span，在内存中脱敏，用 LLM judge 对真实生产交互打分，并将结构化评估结果写回 Dynatrace 作为业务事件，使评估与 trace、指标、告警、看板同处一处。提供 15 个内置 judge 评估器加统计漂移检测，支持 cron 定时与部署到 AWS/GCP/Azure 无服务运行，GitHub Actions 示例支持 CI 阈值门禁。仓库已宣布弃用，仅发布安全更新，评估功能将迁移至 Arize。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个内置 LLM judge 评估器（toxicity、faithfulness、hallucination 等）加 7 天基线漂移检测
- 评估结果写回 Dynatrace 业务事件，可经 DQL 查询并与原始 trace 关联
- 支持 GitHub Actions CI 阈值门禁与部署到 AWS Lambda / Google Cloud Run / Azure Functions
- doctor 命令端到端诊断依赖、权限、凭证与推理探针

## 适用场景

- 对生产环境 LLM 应用与 Agent 的真实交互做持续评估
- 在 CI 中用评估结果作为合并/发布门禁
- 按 cron 定时抽样评估并监控评分漂移

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L26: End-to-end LLM evaluation toolkit for Dynatrace AI Observability.
> L28: `dt-evals` is the main interface. It pulls live `gen_ai.*` spans from your Dynatrace environment, masks sensitive d
> L43: |`dt-eval-deploy`|Deployment resources — Docker image and serverless runners|

## 星数曲线

```mermaid
xychart-beta
    title "dynatrace-oss/dt-evals 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-07 52 → 2026-12-07 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d40edfff3f3d` · [字段定义](../../DATASET.md)*
