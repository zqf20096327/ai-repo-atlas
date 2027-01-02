# defilantech/LLMKube

⭐ 286 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/defilantech/LLMKube) · [官网](https://llmkube.com) · 组织维护

**跨异构 GPU 集群自托管 LLM 推理的 Kubernetes operator**

以 Kubernetes operator 形式管理自托管 LLM 推理：用户定义 Model 与 InferenceService 两个 CRD，operator 处理模型下载、缓存、GPU 调度、健康检查、扩缩容并暴露 OpenAI 兼容 API。支持 NVIDIA CUDA、AMD Vulkan、Intel 与 Apple Silicon Metal 混合集群；Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server/vllm-swift 以访问 Metal GPU；ModelRouter 提供本地与外部提供商间的 fail-closed 策略路由。CRD 均为 v1alpha1，pre-1.0，字段可能在小版本间变更。面向平台与 AI-ops 团队的本地/离线部署。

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

- 异构集群统一编排：NVIDIA、AMD (Vulkan)、Intel、Apple Silicon 共用同一套 CRD
- Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server/vllm-swift，获得完整 Metal GPU 访问
- ModelRouter 提供本地与 Anthropic/OpenAI/LiteLLM 间的 fail-closed 策略路由与 pii/phi 分级
- 多 GPU 分片、模型缓存 PVC 与 OpenAI 兼容流式端点

## 适用场景

- 在本地/离线混合硬件集群上编排 LLM 推理服务
- 让 Mac Studio 与 Linux NVIDIA 节点组成一个受管集群
- 对标注 pii/phi 的请求强制路由到本地后端，禁止落回云端
- 用 Kubernetes YAML 管理模型部署、扩缩容与版本

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  ### The Kubernetes operator for self-hosted LLM inference
> L9:  Three things no other Kubernetes LLM operator combines: Apple Silicon inference as **native macOS processes, not co
> L55: **LLMKube is a Kubernetes operator that turns LLM deployment into a two-resource YAML problem.** Define a `Model` a

## 星数曲线

```mermaid
xychart-beta
    title "defilantech/LLMKube 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 275 --> 288
    line [276, 278, 281, 282, 283, 282, 283, 282, 281, 283, 284, 285, 286, 287, 287]
```

2026-12-04 276 → 2027-01-02 287（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `10bf65086145` · [字段定义](../../DATASET.md)*
