# sahidhossen/hafen

⭐ 5 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sahidhossen/hafen) · [官网](https://sahidhossen.github.io/hafen/) · 个人维护

**Kubernetes operator：在自有集群上部署与扩缩开源 LLM 服务**

Hafen 是一个用于在自有 Kubernetes 集群上服务开源 LLM 的 operator：用户通过单个 ModelDeployment CRD 声明模型，operator 抓取 pod 指标（无需 Prometheus），基于队列深度与 KV cache 使用量自动扩缩并支持缩容到零（路由器在冷启动期间保持请求），提供统一的 OpenAI 兼容端点，并以金丝雀方式发布新版本（基于 p95 首 token 时延与错误率的自动分析与回滚）。vLLM 内置，其他 OpenAI 兼容服务器可通过运行时契约接入。定位为运行少量 GPU 的小团队；单节点单模型，跨节点大模型部署不在范围内。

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

- 基于队列深度与 KV cache 使用量的自动扩缩，支持 scale to zero
- 金丝雀发布及基于 p95 TTFT 与错误率的自动回滚
- 内置 vLLM，通过运行时契约支持自定义 OpenAI 兼容服务器（如 Text Embeddings Inference）
- 单个 ModelDeployment CRD，无需 service mesh/KEDA/Prometheus 依赖

## 适用场景

- 在自有 Kubernetes 集群上部署开源 LLM 服务
- 低流量时段通过缩容到零节省 GPU 资源
- 以金丝雀方式发布新模型版本并自动回滚

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Hafen is a Kubernetes operator for serving open LLMs on your own cluster. You describe a model in one `ModelDeploym
> L27: - **Runtimes differ.** vLLM is built in. Any server with an OpenAI-compatible API can run through the runtime contr

## 星数曲线

```mermaid
xychart-beta
    title "sahidhossen/hafen 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-17", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0f208f19e3f5` · [字段定义](../../DATASET.md)*
