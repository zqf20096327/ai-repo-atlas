# kaito-project/kaito

⭐ 1,049 · Go · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/kaito-project/kaito) · [官网](https://kaito-project.github.io/kaito.sh/) · 组织维护

**在 Kubernetes 集群中自动化部署 LLM 推理/微调/RAG 服务的 Operator**

KAITO 是运行在 Kubernetes 上的 operator 套件，通过 CRD/controller 模式编排 LLM 推理、微调与 RAG 引擎部署。核心机制：用户只提供 GPU 实例类型和 HuggingFace 模型 ID，controller 自动估算显存与 GPU 数量、结合 Karpenter 自动供给 GPU 节点、按拓扑配置并行参数；支持 vLLM 引擎与 LoRA 适配器，集成 Gateway API Inference Extension 做 LLM 路由与 KEDA 自动扩缩容，另有 RAGEngine 管理 RAG 服务。安装通过 helm 或 Terraform，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GPU 显存估算与节点自动供给（NAP/Karpenter），自动选择分布式推理节点数
- 当前推理引擎支持 vLLM，支持全部 vLLM 兼容的 HuggingFace 模型与 LoRA 适配器
- RAGEngine 集成 LlamaIndex，内置 FAISS 向量库，支持 Qdrant/Milvus，/retrieve 采用 RRF 混合检索
- InferenceSet 基于 KEDA 与 vLLM 指标实现按请求负载自动扩缩容

## 适用场景

- 在 Kubernetes 集群中以简化 CRD 方式部署和扩缩 LLM 推理服务
- 托管 RAG 服务，自动组装向量库、嵌入服务与 LLM 端点
- 按 GPU 实例类型自动供给节点运行指定 HuggingFace 模型

## 场景标签

`RAG` `微调` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L15: KAITO is an operator suite that automates LLM model inference, fine-tuning, and RAG (Retrieval Augmented Generation
> L25: KAITO follows the classic Kubernetes Custom Resource Definition (CRD)/controller design pattern for workload orches
> L34:  Currently, only the **vLLM** engine is supported. LoRA adapters are supported. KVCache offloading is enabled by de

## 星数曲线

```mermaid
xychart-beta
    title "kaito-project/kaito 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 1030 --> 1049
    line [1031, 1039, 1040, 1041, 1042, 1044, 1045, 1046, 1045, 1046, 1047, 1046, 1047, 1048, 1047, 1047]
```

2026-11-07 1,031 → 2026-12-08 1,047（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cc61f1a3bc46` · [字段定义](../../DATASET.md)*
