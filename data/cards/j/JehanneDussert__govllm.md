# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**面向受监管环境的自托管 LLM 治理持续监测平台**

由个人开发者独立维护的自托管平台，对 LLM 输出按可配置治理画像（对齐 EU AI Act、GDPR、ANSSI 等 24 项指标）做持续评分：每条回复由本地 LLM-as-a-judge 评估，并依据治理标准自动路由到表现最好的模型。默认配置下生成与评估均经 Ollama 在本地模型上运行，数据不出用户基础设施；通过 Grafana/Prometheus/Langfuse 观测。附带 PyPI 发布的库形态：校验小型 judge 相对人工标注的可信度，不可信时弃权。README 明确指标仅是指标、不构成合规证明。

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

- 6 个内置治理画像与 24 项可配置评估标准（19 项针对 LLM 输出）
- 本地 LLM-as-a-judge 评分 + 按治理标准动态路由模型
- 默认经 Ollama 本地运行，数据留在自有基础设施
- 带 49 例人工标注语料与 preprint 的 judge 有效性研究

## 适用场景

- 法国公共部门等受监管环境部署 LLM 后做持续合规指标监测
- 按 EU AI Act/GDPR/ANSSI 相关指标给 LLM 输出打分并留存证据
- 在自有基础设施上比较多个模型在治理标准下的表现并自动路由

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: - **The platform**: self-hosted continuous monitoring of LLM outputs (chat gateway, judges, Matrix, routing, Arena,
> L31: govllm scores LLM outputs continuously against configurable governance profiles. Each response is evaluated by a lo
> L95: Three independent FastAPI microservices share a `back/shared/` layer (Pydantic schemas + config).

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4b2f84deea23` · [字段定义](../../DATASET.md)*
