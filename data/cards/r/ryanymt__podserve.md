# ryanymt/podserve

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ryanymt/podserve) · 组织维护

**面向 GKE 的一键部署 Hugging Face 模型服务栈**

podserve 是部署在用户自有 GCP 项目中的开源自托管栈：指向 Hugging Face Hub 上的模型后，先在不占用 GPU 的情况下计算硬件规格与引擎参数，将权重按 commit SHA 缓存到 Cloud Storage，按需开通 GKE Autopilot GPU 节点，并通过 GKE Inference Gateway 在 VPC 内提供统一的 OpenAI 兼容 /v1 端点。提供 CLI（init/plan/deploy/list/status/caches/delete/port-forward）与集群内 operator（kubectl apply ModelService 亦可）。支持文本/视觉/嵌入/重排模型、量化权重、工具调用与 LoRA 多适配器共载；含自动扩缩容、缩容到零、GPU 配额检查与 Cloud Monitoring 仪表盘。限制：端点仅限 VPC 内部，尚无 API key 与外部入口；唤醒需等待节点 2-4 分钟；不支持语音/视频/图像生成。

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

- podserve plan 在调度 GPU 前读取模型配置，计算 GPU 数量、张量并行与 KV cache 容量
- 单一 OpenAI 兼容 /v1 端点按 model 字段路由多模型，/v1/models 列出全部
- LoRA 适配器热插拔：增删适配器不重启 pod、不中断进行中的回答
- 集群内 operator 调谐 ModelService CRD，失败时保留原因并释放 GPU 节点

## 适用场景

- 在自己的 GCP 项目里部署 Hugging Face 上的开源模型并提供 API
- 在单张 GPU 上以 LoRA 服务多个微调版本
- 对推理服务做扩缩容、缩容到零与成本归属管理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **podserve** is an open-source stack for deploying and serving Hugging Face models on Google Kubernetes Engine (GKE)
> L5: Point podserve at a model on the Hugging Face Hub and it computes the hardware sizing and engine settings before any
> L38: - **Operator (v0.2, `podserve-operator`):** reconciles each `ModelService` custom resource (`podserve.dev/v1alpha1`

## 星数曲线

```mermaid
xychart-beta
    title "ryanymt/podserve 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 69
    line [11, 62, 61, 60, 62, 63, 64, 64]
```

2026-12-04 11 → 2027-01-02 64（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b46ebc50313e` · [字段定义](../../DATASET.md)*
