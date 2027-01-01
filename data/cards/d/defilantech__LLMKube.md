# defilantech/LLMKube

⭐ 287 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/defilantech/LLMKube) · [官网](https://llmkube.com) · 组织维护

**面向平台/AIOps 团队的自托管 LLM 推理 Kubernetes operator**

LLMKube 是一个 Kubernetes operator，通过 Model 与 InferenceService 两个 CRD 声明式管理自托管 LLM 推理：处理模型下载、缓存、GPU 调度、健康检查、扩缩容并暴露 OpenAI 兼容 API。支持 NVIDIA CUDA、AMD Vulkan、Intel 与 Apple Silicon Metal 的异构集群，Metal Agent 以原生 macOS 进程运行 llama-server 等引擎获取 Metal GPU 访问。ModelRouter 提供本地与外部 provider 间的 fail-closed 策略路由。CRD 均为 v1alpha1，字段可能在次版本间变更。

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

- 单一 operator 管理含 NVIDIA/AMD(Vulkan)/Intel/Apple Silicon 的异构 GPU 集群
- Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server/vllm-swift 并注册回集群
- ModelRouter 提供带 pii/phi fail-closed 语义的本地/云端策略路由
- OpenAI 兼容端点，支持多 GPU 分片与模型缓存 PVC

## 适用场景

- 在本地机房混合 GPU 硬件上自托管推理，控制成本与数据隐私
- air-gapped 环境下用 Kubernetes 统一编排 LLM 推理
- 让 agent 在本地模型与 Claude/GPT 之间按策略选择性路由请求
- 把 Mac Studio 的 Metal GPU 纳入 Kubernetes 推理集群

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  ### The Kubernetes operator for self-hosted LLM inference
> L55: **LLMKube is a Kubernetes operator that turns LLM deployment into a two-resource YAML problem.** Define a `Model` a

## 星数曲线

```mermaid
xychart-beta
    title "defilantech/LLMKube 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 273 --> 288
    line [274, 276, 278, 281, 282, 283, 282, 283, 282, 281, 283, 284, 285, 286, 287, 287]
```

2026-12-03 274 → 2027-01-01 287（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7c50364f90eb` · [字段定义](../../DATASET.md)*
