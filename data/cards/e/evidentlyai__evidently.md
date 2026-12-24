# evidentlyai/evidently

⭐ 8,173 · Jupyter Notebook · Apache-2.0 · 推送 2026-09-29 · [GitHub](https://github.com/evidentlyai/evidently) · [官网](https://discord.gg/xZjKRaNp8b) · 组织维护

**开源 ML/LLM 系统评测、测试与监控框架（100+ 指标）**

Python 库，用于评估、测试和监控 ML 与 LLM 系统，覆盖表格数据与文本、预测任务与生成任务（含 RAG）。提供 100+ 内置指标（数据漂移、数据质量、分类/回归、LLM judges 等）与自定义指标接口。两种工作形态：Report（评估摘要）与 Test Suite（加 pass/fail 条件，用于回归测试/CI/CD/数据校验）；另提供可自托管的监控 UI，或注册托管的 Evidently Cloud。输出支持 HTML/JSON/Python 字典。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 内置指标：数据漂移（20+ 统计检验）、文本描述符、LLM 输出评估、分类/回归/排序/推荐
- Report 可转为带 pass/fail 条件的 Test Suite，支持从参考数据自动生成条件
- 可自托管的监控 UI 仪表盘，另有托管的 Evidently Cloud
- Python 接口编写自定义指标

## 适用场景

- 对模型/数据管道做离线评估与数据漂移检测
- 在 CI/CD 中对模型与数据做回归测试
- 上线后自托管监控面板持续跟踪 ML/LLM 系统质量
- 对 LLM 输出做情感、毒性、语义相似度等评估

## 场景标签

`模型评测` `LLM 可观测性` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L3:  An open-source framework to evaluate, test and monitor ML and LLM-powered systems.
> L25: Evidently is an open-source Python library to evaluate, test, and monitor ML and LLM systems—from experiments to pr
> L31: * 🚦 Both offline evals and live monitoring.

## 星数曲线

```mermaid
xychart-beta
    title "evidentlyai/evidently 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8072 --> 8182
    line [8081, 8082, 8085, 8086, 8089, 8090, 8093, 8092, 8094, 8098, 8099, 8107, 8110, 8123, 8128, 8136, 8137, 8141, 8148, 8151, 8156, 8162, 8164, 8168, 8169, 8171, 8173]
```

2026-11-25 8,081 → 2026-12-24 8,173（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `c5aed5c3b830` · [字段定义](../../DATASET.md)*
