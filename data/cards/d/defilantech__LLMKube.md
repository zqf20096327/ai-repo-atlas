# defilantech/LLMKube

⭐ 282 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/defilantech/LLMKube) · [官网](https://llmkube.com) · 组织维护

**跨异构 GPU 集群自托管 LLM 推理的 Kubernetes operator**

LLMKube 是一个 Go 编写的 Kubernetes operator，通过 Model 与 InferenceService 两个 CRD 把 LLM 部署变成声明式 YAML：自动下载权重与缓存、GPU 调度、健康检查、扩缩容并暴露 OpenAI 兼容 API。支持 llama.cpp、vLLM、TGI、mlx-server 等推理运行时；Metal Agent 以原生 macOS 进程运行引擎，使 Apple Silicon 节点与 NVIDIA/AMD(Vulkan)/Intel 节点纳入同一控制平面。ModelRouter 在本地模型与外部 provider 之间做 fail-closed 策略路由。面向平台与 AI 运维团队，当前为 pre-1.0，CRD 均为 v1alpha1。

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

- Model/InferenceService 两个 CRD 声明式管理模型下载、缓存、调度与服务暴露
- Metal Agent 以原生 macOS 进程运行 llama-server/mlx-server，绕过容器无法访问 Metal GPU 的限制
- ModelRouter 提供带预算与 fail-closed 语义的本地/云端策略路由，pii/phi 请求只落本地后端
- 兼容 OpenAI SDK、LangChain、LlamaIndex 等 OpenAI API 生态

## 适用场景

- 在企业内网或离线（air-gapped）环境统一管理跨 NVIDIA/Mac/AMD 节点的 LLM 推理
- 通过 kubectl 与 YAML 声明式部署、扩缩容自托管模型
- 构建本地模型为主、按策略选择性调用云端 Claude/GPT 的 agent 基础设施
- homelab 中把 Mac Studio 与 Linux GPU 服务器组成一个推理集群

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  ### The Kubernetes operator for self-hosted LLM inference
> L9:  Three things no other Kubernetes LLM operator combines: Apple Silicon inference as **native macOS processes, not co
> L55: **LLMKube is a Kubernetes operator that turns LLM deployment into a two-resource YAML problem.** Define a `Model` a

## 星数曲线

```mermaid
xychart-beta
    title "defilantech/LLMKube 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 265 --> 284
    line [266, 267, 266, 267, 268, 271, 273, 274, 276, 278, 281, 282, 283, 283]
```

2026-11-13 266 → 2026-12-12 283（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4807a8a69f7b` · [字段定义](../../DATASET.md)*
