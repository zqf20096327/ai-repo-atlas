# ryanymt/podserve

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ryanymt/podserve) · 组织维护

**在 GKE 上一条命令部署 Hugging Face 模型并提供 OpenAI 兼容 API**

面向自有 GCP 项目的开源部署栈：将 Hugging Face Hub 上的模型部署到 GKE Autopilot，由 vLLM 提供 OpenAI 兼容的 /v1 推理端点。部署前用零 GPU 规划器读取模型配置、校验架构支持并计算 GPU 数量与并行度；权重按 commit SHA 缓存到 Cloud Storage，集群内 operator 通过 ModelService 自定义资源协调每个模型，支持自动扩缩容、缩至零、视觉/嵌入/重排/量化模型与工具调用，并内置 Cloud Monitoring 观测仪表盘。当前仅支持 NVIDIA L4（规划器可建模 A100/H100），端点仅限 VPC 内部，API key、LoRA、语音/图像生成尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- podserve plan 零 GPU 计算硬件规格与引擎参数，配额不足时拒绝部署
- in-cluster operator 调和 ModelService CR，kubectl apply 即可上模型
- 一个 OpenAI 兼容 /v1 端点按 model 字段路由多模型，含流式
- 支持文本、视觉、嵌入、reranker、AWQ/GPTQ/FP8 量化与工具调用

## 适用场景

- 在自己的 GCP 项目里私有部署 Hugging Face 开源模型
- 为多个 LLM 提供统一的 OpenAI 兼容推理端点
- 需要缩至零与自动扩缩容的低频推理服务
- 在共享项目中按标签独立核算 GPU 推理成本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **podserve** is an open-source stack for deploying and serving Hugging Face models on Google Kubernetes Engine (GKE)
> L5: Point podserve at a model on the Hugging Face Hub and it computes the hardware sizing and engine settings before any
> L37: - **Operator (v0.2, `podserve-operator`):** reconciles each `ModelService` custom resource (`podserve.dev/v1alpha1`

## 星数曲线

```mermaid
xychart-beta
    title "ryanymt/podserve 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 68
    line [11, 62, 61, 60, 62, 63, 63]
```

2026-11-30 11 → 2026-12-29 63（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7930cce953d4` · [字段定义](../../DATASET.md)*
