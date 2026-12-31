# grafana/o11y-bench

⭐ 96 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/grafana/o11y-bench) · [官网](https://o11ybench.ai/) · 组织维护

**基于 Harbor 的可观测性 LLM agent 开源基准评测套件**

在 Harbor 之上构建的可观测性/SRE 任务基准，将 agent 运行在含 Prometheus、Loki、Tempo 的真实 Grafana 环境中。仓库提供任务规格、默认自定义 agent、确定性检查加 rubric 的评分逻辑，以及合成观测环境的 Docker 镜像。每次运行产出机器可读工件与 HTML 报告，任务由 tasks-spec/ 生成并支持断点续跑、自定义 agent 导入路径、gcx CLI 与 mcp-grafana 两种接入方式。需本地安装 mise、uv、Docker 及模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实 Grafana 栈（Prometheus/Loki/Tempo）作为评测环境
- 确定性检查 + rubric 评分，产出 HTML 报告与机器可读工件
- 支持默认 agent、Harbor 内置 agent 与自定义导入路径
- 标准套件覆盖 Anthropic/OpenAI/Google 多模型与推理档位矩阵

## 适用场景

- 评测 LLM agent 在 SRE 排查任务上的表现
- 对比不同模型在可观测性任务上的成绩
- 接入自定义 agent 跑同一基准矩阵

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: `o11y-bench` is an open benchmark for evaluating LLM agents on observability and SRE tasks.
> L13: Grafana stack with Prometheus, Loki, and Tempo.
> L35: 4. Grades the result against deterministic checks plus rubric criteria

## 星数曲线

```mermaid
xychart-beta
    title "grafana/o11y-bench 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 80 --> 97
    line [81, 82, 84, 89, 90, 91, 92, 93, 94, 95, 96, 96]
```

2026-12-02 81 → 2026-12-31 96（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3e9eb7f6681f` · [字段定义](../../DATASET.md)*
