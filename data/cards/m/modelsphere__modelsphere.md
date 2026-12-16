# modelsphere/modelsphere

⭐ 654 · Shell · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/modelsphere/modelsphere) · [官网](https://modelsphere.tech) · 组织维护 · 中文 README

**面向企业的开源 LLM 推理服务基础设施平台**

运行在 Kubernetes 上的 LLM 推理基础设施，覆盖部署、路由、扩缩容与可观测性。组件包括 OpenAI 兼容入口 higress、会话亲和路由 llm-openresty、前缀匹配路由 CART、基于 KV 缓存压力与队列深度等信号的自动扩缩 llm-operator、卡死检测 sidecar hang-watcher，以及 sglang/vllm 的 Helm 图表与社区门户 console。支持 NVIDIA GPU 与华为昇腾等异构加速器，提供 Docker 无 Kubernetes 部署路径与离线安装文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 TTFT、输出速度等实时指标的动态限流
- Prefill/Decode 分离与统一 L3 KV 缓存池架构
- 服务中断时将请求迁移至健康实例并续写
- 支持 NVIDIA GPU、昇腾等多类加速器统一服务栈

## 适用场景

- 在 Kubernetes 集群上部署和管理多模型推理服务
- 混合 NVIDIA 与昇腾环境的统一模型服务
- 需要按服务质量动态限流与自动扩缩的推理平台

## 场景标签

`推理引擎` `LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: ModelSphere is an open-source LLM inference platform designed to make production-grade model serving simple, effici
> L23: - **Broad Heterogeneous Accelerator Support.** Provides a unified serving stack across NVIDIA GPUs, Huawei Ascend, 
> L105: |sglang, vllm charts|The engine binaries are upstream; the charts are what makes them serve: shutdown that drains 

## 星数曲线

```mermaid
xychart-beta
    title "modelsphere/modelsphere 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 145 --> 700
    line [191, 193, 194, 195, 196, 197, 199, 275, 328, 372, 393, 409, 430, 454, 459, 506, 527, 582, 604, 630, 636, 654]
```

2026-11-17 191 → 2026-12-16 654（+463）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6ba10005b5dd` · [字段定义](../../DATASET.md)*
