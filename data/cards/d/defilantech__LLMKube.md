# defilantech/LLMKube

⭐ 285 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/defilantech/LLMKube) · [官网](https://llmkube.com) · 组织维护

**Kubernetes 运维团队的异构 GPU 集群自托管 LLM 推理编排器**

以 Kubernetes operator 形式将自托管 LLM 部署抽象为 Model 与 InferenceService 两个 CRD，负责模型下载缓存、GPU 调度、健康检查、扩缩容与 OpenAI 兼容 API 暴露。支持 NVIDIA CUDA、AMD Vulkan、Intel 与 Apple Silicon Metal 混合集群；Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server 等引擎绕开容器无法访问 Metal GPU 的限制；ModelRouter 在本地与外部模型间做 fail-closed 策略路由。面向本地化/隔离网络的平台与 AI 运维团队，当前为 pre-1.0，CRD 均为 v1alpha1。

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

- Model/InferenceService/ModelRouter 三个 CRD 定义部署与路由
- Metal Agent 以原生 macOS 进程提供 Metal GPU 推理
- NVIDIA/AMD Vulkan/Intel/Apple Silicon 异构集群统一编排
- pii/phi 标记请求的 fail-closed 本地路由（HTTP 503 而非回落云端）

## 适用场景

- 在企业本地机房管理混合 NVIDIA/Mac 硬件的 LLM 推理集群
- 隔离网络（air-gapped）环境下自托管推理服务
- 让本地模型按策略把部分请求交给外部 API 而不泄露 pii/phi 流量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  ### The Kubernetes operator for self-hosted LLM inference
> L9:  Three things no other Kubernetes LLM operator combines: Apple Silicon inference as **native macOS processes, not co
> L55: **LLMKube is a Kubernetes operator that turns LLM deployment into a two-resource YAML problem.** Define a `Model` a

## 星数曲线

```mermaid
xychart-beta
    title "defilantech/LLMKube 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 266 --> 286
    line [267, 268, 271, 273, 274, 276, 278, 281, 282, 283, 282, 283, 282, 281, 283, 284, 285]
```

2026-11-25 267 → 2026-12-24 285（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8213e3da2f51` · [字段定义](../../DATASET.md)*
