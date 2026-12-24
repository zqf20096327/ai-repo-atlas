# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**给受监管环境的 LLM 应用提供自托管持续治理监控**

自托管的 LLM 治理监控平台：通过本地 LLM-as-a-judge 对每条模型输出按可配置的治理画像（profiles）持续评分，标准映射 EU AI Act、GDPR、ANSSI、OWASP LLM Top 10 等框架；依据治理指标自动路由到最佳模型，数据不出本地基础设施。由 FastAPI 微服务组成，经 docker compose 部署，配套 Langfuse、Grafana、Prometheus 可观测栈。内置 6 个画像、24 条标准（默认启用 8 条）；仅部分标准有 49 例人工标注语料验证，其余为探索性。附带 arXiv 预印本与标注语料，明确声明是指标而非合规证明。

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

## 能力要点

- 本地 LLM-as-a-judge 持续评分，标准映射 EU AI Act / GDPR / ANSSI / OWASP LLM Top 10
- 运行时可切换治理画像， Criteria 与权重不重启服务即可生效
- 6 个内置画像、24 条标准，全部可从 UI 配置
- 基于治理标准的动态模型路由与 Grafana/Prometheus 可观测性

## 适用场景

- 法国公共部门部署 LLM 后持续监控输出合规性指标
- 上线半年后回溯论证当时模型选型的依据
- 在不外发数据的前提下对比多个本地模型在治理标准上的表现

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Self-hosted LLM governance monitoring for regulated environments. Continuous scoring with indicators aligned with th
> L25: govllm scores LLM outputs continuously against configurable governance profiles. Each response is evaluated by a lo
> L86: Three independent FastAPI microservices share a `back/shared/` layer (Pydantic schemas + config).

## 星数曲线

```mermaid
xychart-beta
    title "JehanneDussert/govllm 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-25 30 → 2026-12-24 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `377ec9da7844` · [字段定义](../../DATASET.md)*
