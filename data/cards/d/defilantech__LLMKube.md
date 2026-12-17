# defilantech/LLMKube

⭐ 282 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/defilantech/LLMKube) · [官网](https://llmkube.com) · 组织维护

**面向平台团队的 Kubernetes LLM 推理编排 operator**

一个用 Go 编写的 Kubernetes operator，把自托管 LLM 推理简化为 `Model` 与 `InferenceService` 两个 CRD：自动下载与缓存模型权重、调度 GPU、健康检查、扩缩容并暴露 OpenAI 兼容 API。支持 NVIDIA CUDA、AMD Vulkan、Intel、Apple Silicon Metal 混合集群，其中 Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server 以访问 Metal GPU。ModelRouter 在本地与外部模型之间做 fail-closed 策略路由。安装提供 brew 与 Helm。CRD 均为 v1alpha1，字段可能在版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 operator 统一管理 NVIDIA/AMD/Intel/Apple Silicon 异构集群
- Metal Agent 以原生 macOS 进程运行 llama-server 与 mlx-server，直接访问 Metal GPU
- ModelRouter 提供本地与外部模型间的 fail-closed 策略路由（按 header 标记 pii/phi）
- 暴露 OpenAI 兼容端点，可配合 OpenAI SDK/LangChain/LlamaIndex 使用

## 适用场景

- 在企业本地混合硬件集群上自托管 LLM 推理
- 把 Mac Studio 与 Linux GPU 节点纳入同一 Kubernetes 控制面
- 让 agent 按策略在本地模型与云端模型间分流请求
- 在气隙（air-gapped）环境中部署推理服务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  ### The Kubernetes operator for self-hosted LLM inference
> L9:  Three things no other Kubernetes LLM operator combines: Apple Silicon inference as **native macOS processes, not co
> L55: **LLMKube is a Kubernetes operator that turns LLM deployment into a two-resource YAML problem.** Define a `Model` a

## 星数曲线

```mermaid
xychart-beta
    title "defilantech/LLMKube 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 265 --> 284
    line [267, 266, 267, 268, 271, 273, 274, 276, 278, 281, 282, 283, 282, 283, 282, 282]
```

2026-11-18 267 → 2026-12-17 282（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a3c5ff782524` · [字段定义](../../DATASET.md)*
