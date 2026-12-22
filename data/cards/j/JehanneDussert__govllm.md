# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**面向受监管环境的自托管 LLM 治理持续监测工具**

自托管的 LLM 治理监测平台：以本地 LLM-as-a-judge 对模型输出按可配置治理档案持续打分，指标对齐 EU AI Act、GDPR、ANSSI 等框架（作者声明为指标而非合规证明）。按治理标准自动为各用例选型并动态路由；数据不出本地基础设施。由 FastAPI 微服务构成，通过 Docker Compose 启动，配 Grafana/Prometheus/Langfuse 观测，附 49 例标注语料与 arXiv 预印本，个人项目，EUPL-1.2 许可。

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

- 本地 LLM-as-a-judge 持续打分，24 项准则映射 EU AI Act/GDPR/ANSSI/OWASP
- 6 个内置治理档案，运行时切换准则与权重无需重启服务
- 按治理标准自动选型与动态路由，Grafana/Prometheus/Langfuse 观测
- 本地模型经 Ollama 运行，数据不出本地基础设施

## 适用场景

- 法国公共部门等受监管环境部署 LLM 前的持续治理监测
- 按 EU AI Act/GDPR 指标对比各模型在本机构用例上的表现
- 追踪 prompt injection、数据泄漏等安全准则的输出合规状况

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Self-hosted LLM governance monitoring for regulated environments. Continuous scoring with indicators aligned with th
> L25: govllm scores LLM outputs continuously against configurable governance profiles. Each response is evaluated by a lo
> L86: Three independent FastAPI microservices share a `back/shared/` layer (Pydantic schemas + config).

## 星数曲线

```mermaid
xychart-beta
    title "JehanneDussert/govllm 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-23 30 → 2026-12-22 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8ef7e91e0d18` · [字段定义](../../DATASET.md)*
