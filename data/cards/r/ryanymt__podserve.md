# ryanymt/podserve

⭐ 60 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ryanymt/podserve) · 个人维护

**在自有 GCP 项目中用 vLLM 于 GKE 部署 Hugging Face 模型的 CLI**

面向拥有 GCP 项目的运维与开发者：指向 Hugging Face Hub 上的模型后，podserve 先离线计算硬件规格与引擎参数（plan），将权重按 commit SHA 缓存到 Cloud Storage，按需在 GKE Autopilot 上调度 NVIDIA L4 GPU，并通过 GKE Inference Gateway 在 VPC 内提供统一的 OpenAI 兼容 /v1 端点。包含 in-cluster operator（ModelService CRD）、自动伸缩与缩容到零、GPU 配额检查、Cloud Monitoring 监控面板。当前仅支持 text-generation 模型与 nvidia-l4 GPU（plan 可建模 A100/H100）；端点不对外暴露，API key 与限流未实现；唤醒需等待 GPU 节点 2-4 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 零 GPU planner：读取 config.json 计算 GPU 数量、tensor parallelism 与 KV cache 容量
- operator 基于 ModelService CRD 协调模型部署，kubectl apply 即可上线
- 按模型自动伸缩、缩容到零，GPU 节点随 delete 释放
- Terraform 一键开通 VPC、私有 GKE Autopilot 集群与 Cloud Monitoring 面板

## 适用场景

- 在自己的 GCP 项目里私有化部署 Hugging Face 开源模型并提供 OpenAI 兼容 API
- 用 scale-to-zero 与 spot GPU 控制推理成本
- 通过 kubectl apply ModelService 管理 Kubernetes 上的 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **podserve** is an open-source stack for deploying and serving Hugging Face models on Google Kubernetes Engine (GKE)
> L5: Point podserve at a model on the Hugging Face Hub and it computes the hardware sizing and engine settings before any

## 星数曲线

```mermaid
xychart-beta
    title "ryanymt/podserve 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 6 --> 67
    line [11, 62, 61, 60]
```

2026-11-27 11 → 2026-12-26 60（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e364521e57a9` · [字段定义](../../DATASET.md)*
