# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**面向监管环境的自托管 LLM 治理持续监控工具**

对 LLM 输出按可配置治理档案做持续评分的运行时监控框架，档案映射 EU AI Act、GDPR、ANSSI、OWASP LLM Top 10、RGAA 等框架，含 4 个内置档案与 14 条可配置判据。由三个 FastAPI 微服务组成，用本地 Ollama 模型做 LLM-as-a-judge 评分，按治理标准自动路由到最优模型，可观测性通过 Langfuse、Prometheus、Grafana 提供，数据不出本地基础设施。附带 49 例标注语料与 preprint 验证 judge 有效性。面向法国公共部门等受监管环境的 LLM 部署者。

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

- 按 EU AI Act/GDPR/ANSSI 等框架映射的 4 个内置治理档案与 14 条判据
- 本地 LLM-as-a-judge 持续评分与按治理标准的动态模型路由
- 数据不出本地基础设施（Ollama 本地推理）
- 49 例标注语料与 preprint 量化 judge 一致率与位置偏差

## 适用场景

- 受监管行业上线 LLM 后持续证明合规状态
- 按治理标准而非性能指标在多个模型间自动路由
- 审计 LLM 输出的透明度、人工监督与数据泄漏风险

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Self-hosted LLM governance monitoring for regulated environments. Continuous scoring against EU AI Act, GDPR, and AN
> L23: govllm scores LLM outputs continuously against configurable governance profiles. Each response is evaluated by a lo
> L31: No data leaves your infrastructure. Local models via Ollama. Observable via Grafana and Prometheus.

## 星数曲线

```mermaid
xychart-beta
    title "JehanneDussert/govllm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-20 30 → 2026-12-19 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `72f4c4fa611b` · [字段定义](../../DATASET.md)*
