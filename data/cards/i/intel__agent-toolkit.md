# intel/agent-toolkit

⭐ 65 · Shell · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/intel/agent-toolkit) · 组织维护

**在 Intel 平台部署生产级 Agentic AI 基础设施的集成工具包**

面向在 Intel® Xeon 与 GPU 平台上运营 agent 系统的团队：一键安装 API 网关（LiteLLM）、短期/长期记忆（Redis、PostgreSQL+pgvector）、沙箱化代码执行与可观测性（Langfuse、Prometheus、Grafana），并提供模型推理与路由（vLLM、SGLang、云 LLM）。应用保持 OpenAI 兼容 API，LangGraph、CrewAI 等框架仅需改 base URL 和 key 即可接入；数据与权重留在本地，CPU 可承担记忆与协调，无需 GPU。支持单机、多节点、Docker Compose 及机架级部署，Toolkit Manager 负责安装、更新与拆除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成网关、记忆、沙箱、可观测性的 agent 基础设施栈，由 Toolkit Manager 一键安装
- OpenAI 兼容 API，兼容 LangGraph/CrewAI/OpenClaw/Microsoft Agent Framework
- 记忆、工具与协调运行于 CPU，无需 GPU，数据与权重留在本地
- 支持单机到机架级部署（Ansible、Helm、Kubernetes 或 Docker Compose）

## 适用场景

- 在自有 Intel 服务器上搭建 agent 平台并保持数据不出本地
- 为已有 LangGraph/CrewAI 应用补齐记忆、网关与沙箱等基础设施
- 从单机原型扩展到多节点/机架级 agent 部署

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: > An agentic AI stack with an API gateway, inference routing, agent memory, sandboxed code execution, and observabi
> L39: The toolkit is framework-agnostic. Agents built with LangGraph, CrewAI, Microsoft Agent Framework, OpenClaw, or any
> L18: Intel® Agent Toolkit is that plumbing on **Intel® Platforms** you already operate. Toolkit Manager installs, update

## 星数曲线

```mermaid
xychart-beta
    title "intel/agent-toolkit 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 66
    line [54, 55, 56, 58, 59, 60, 64, 65]
```

2026-11-20 54 → 2026-12-18 65（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ea902562f2e0` · [字段定义](../../DATASET.md)*
