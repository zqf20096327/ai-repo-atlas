# Sam-2610/Text2sql-llmops

⭐ 5 · Python · 推送 2026-12-05 · [GitHub](https://github.com/Sam-2610/Text2sql-llmops) · [官网](https://huggingface.co/Sam-2610/Llama-3.2-3B-Text2SQL-GGUF) · 个人维护

**微调 Text-to-SQL 模型的端到端 LLMOps 流水线**

围绕微调后的 Llama 3.2 3B 模型构建的 LLMOps 流水线：模型将问题加数据库 schema 转为 SQL。流水线覆盖基于执行准确率的评测（150 题评测集，66.7% 执行准确率、98% 有效 SQL）、MLflow 追踪与按 HF revision 锁定的模型注册、GGUF 量化、FastAPI + Docker 部署（stub/llamacpp 可插拔后端）、GitHub Actions CI 与准确率门禁、Prometheus/Grafana 监控、用户反馈回流为评测用例及漂移检测。面向需要管理 LLM 服务生命周期的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于执行准确率的评测 harness，每次运行记录到 MLflow
- CI 中设准确率门禁，候选模型达标才可晋升
- POST /feedback 收集纠错 SQL 并转成新评测用例
- drift_check.py 比对流量统计基线，漂移时以非零码退出

## 适用场景

- 为微调后的 Text-to-SQL 模型搭建评测、注册与部署流水线
- 通过反馈接口收集纠错并持续扩充评测集
- 用 Prometheus/Grafana 监控 SQL 生成服务的延迟与质量指标

## 场景标签

`MLOps` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An end-to-end LLMOps pipeline around a fine-tuned Llama 3.2 3B model that turns a question plus a database schema in
> L24: - **Evaluation.** A harness scores execution accuracy and valid-SQL rate; every run is logged to MLflow. Golden tes
> L26: - **CI.** GitHub Actions runs the tests and builds the Docker image. A separate eval-gate workflow checks a candida

## 星数曲线

```mermaid
xychart-beta
    title "Sam-2610/Text2sql-llmops 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-12 3 → 2026-12-18 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `072c054fd067` · [字段定义](../../DATASET.md)*
