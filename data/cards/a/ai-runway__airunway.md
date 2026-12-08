# ai-runway/airunway

⭐ 109 · Go · Apache-2.0 · 推送 2026-11-14 · [GitHub](https://github.com/ai-runway/airunway) · [官网](https://ai-runway.github.io/airunway/) · 组织维护

**Kubernetes 上部署管理多后端 LLM 推理的 Web 平台**

AI Runway 提供 Web UI 与统一的 Kubernetes CRD（ModelDeployment），用于在多个推理 provider 上部署和管理大语言模型，无需手写 YAML。用户可在 UI 中浏览 HuggingFace 模型目录、检查 GPU 适配并一键部署；控制器自动选择引擎与 provider 并生成对应资源，输出统一状态。支持 vLLM、SGLang、TensorRT-LLM、llama.cpp 等引擎，经 NVIDIA Dynamo、KubeRay、KAITO、LLM-D 等 shim 接入。API 尚不稳定，项目仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 ModelDeployment CRD 跨 provider 部署
- 支持 vLLM/SGLang/TensorRT-LLM/llama.cpp 多引擎
- Gateway API Inference Extension 集成与 Headlamp 插件
- 实时状态、日志、Prometheus 指标监控与 GPU 成本估算

## 适用场景

- 在 Kubernetes 集群中通过 UI 部署 HuggingFace 上的 LLM
- 以统一 CRD 管理跨多个推理 provider 的模型部署
- 对推理服务做日志、指标与成本监控

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Deploy and manage large language models on Kubernetes — no YAML required.
> L12: AI Runway gives you a web UI and a unified Kubernetes CRD (`ModelDeployment`) to deploy models across multiple infe
> L22: - 🔧 **Multiple Engines** — vLLM, SGLang, TensorRT-LLM, llama.cpp

## 星数曲线

```mermaid
xychart-beta
    title "ai-runway/airunway 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-08"]
    y-axis "stars" 101 --> 110
    line [102, 104, 103, 105, 106, 108, 109, 109]
```

2026-11-08 102 → 2026-12-08 109（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d1984803187d` · [字段定义](../../DATASET.md)*
