# BerriAI/inference-stack

⭐ 33 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/BerriAI/inference-stack) · [官网](https://inferencestack.io) · 组织维护

**一条命令部署的开源推理栈：路由+调度+推理+可观测**

将 LiteLLM（模型路由与统一 API）、llm-d（按缓存与队列数据选择 vLLM 副本）、vLLM（在 GPU 上运行 Hugging Face 模型）、Lens（agent 追踪）与 Grafana（指标）组合为一键部署的推理栈，由 Prometheus 采集指标。支持 Docker Compose、Kubernetes Helm 与 AWS 启动三种部署路径；无 GPU 时可在设置中启用模拟模式返回预设响应。MIT 许可，安装器生成 admin 密码，AWS 路径需付费账号且 GPU 默认四小时后移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令部署 LiteLLM + llm-d + vLLM + Lens + Grafana 组合栈
- 支持 Docker Compose、Kubernetes Helm、AWS 三种部署方式
- 无 GPU 时启用 Simulate 模式返回预设响应
- llm-d 依据缓存与队列数据为请求选择 vLLM 副本

## 适用场景

- 在自己的 AWS 账号中租用 GPU 部署模型推理
- 在现有 Kubernetes 集群用 Helm 搭建推理栈
- 通过 Lens 查看 agent 追踪、Grafana 查看流量与健康指标

## 场景标签

`模型网关` `LLM 可观测性` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L14: Apps send requests to LiteLLM for model routing, then llm-d selects a vLLM replica. Hugging Face supplies model wei
> L18: Use AWS to rent GPUs in your own account, Docker Compose on one machine, or Kubernetes with Helm on an existing clu

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/inference-stack 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18 --> 34
    line [19, 28, 31, 32, 33, 33]
```

2026-11-23 19 → 2026-12-12 33（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d6b1cd228fa6` · [字段定义](../../DATASET.md)*
