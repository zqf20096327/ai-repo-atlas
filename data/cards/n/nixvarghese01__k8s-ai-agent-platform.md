# nixvarghese01/k8s-ai-agent-platform

⭐ 10 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nixvarghese01/k8s-ai-agent-platform) · 个人维护

**单笔记本自托管的 AI Agent 与 RAG 平台**

在 k3s（WSL2）上以 GitOps 方式部署的自托管 AI 平台：LangGraph Agent 通过 MCP 工具对本地文件、扫描件做带引文的 RAG 问答，LiteLLM 网关在 Ollama 前做模型路由，并用 26 题黄金集做规则化评估与质量门。同时集成 MLflow/Dagster/BentoML 的经典 ML 训练与推理链路、OpenTelemetry 追踪、Authelia SSO 与 Argo CD。仅 CPU 运行，核心约需 13.7 GB RAM，无需云、GPU 或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph Agent + 六个 MCP 工具服务器，新增工具只需改配置
- LiteLLM 网关路由 Ollama 模型，规则化评估门与一键回滚
- Dagster/MLflow/BentoML/Evidently 构成的 MLOps 链路
- OpenTelemetry 追踪与 Prometheus/Grafana 可观测性

## 适用场景

- 在本地笔记本上私有地跑聊天、文档问答与邮件分诊
- 用 GitOps 方式运维一套完整的 LLM/ML 平台
- 对自有文档与扫描件做带来源引文的检索问答
- 在自己机器上练习 LLMOps（评估、追踪、回滚）流程

## 场景标签

`RAG` `文档问答` `模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: Self-hosted AI Agent Platform on Kubernetes
> L26: - **LLM gateway and model routing.** LiteLLM in front of Ollama: pick a model per use case (chat, agent, e-mail) in
> L66: - Operate it like production: GitOps deployment, CI/CD, tracing, metrics, dashboards.

## 星数曲线

```mermaid
xychart-beta
    title "nixvarghese01/k8s-ai-agent-platform 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-17", "2026-12-21"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-21 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `61218911f2c8` · [字段定义](../../DATASET.md)*
