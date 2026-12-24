# modelsphere/modelsphere

⭐ 694 · Shell · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/modelsphere/modelsphere) · [官网](https://modelsphere.tech) · 组织维护 · 中文 README

**面向生产的 LLM 推理基础设施：异构加速器上一键部署与调度**

基于 Kubernetes 的开源 LLM 推理平台，覆盖部署、路由、扩缩容与可观测全链路。核心组件包括 OpenAI 兼容入口 higress、会话亲和路由器、前缀缓存感知路由（CART）、基于 KV-cache 压力与队列深度的 llm-operator 自动扩缩容，以及 sglang/vllm 的 Helm 图表。支持 NVIDIA GPU、华为昇腾、Iluvatar CoreX 等异构加速器，提供 Prefill/Decode 分离与 L3 KV cache 池等架构，另有 GUI 控制台与基于真实负载的 AutoTune（预览版）。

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

- 支持 NVIDIA/昇腾/Iluvatar CoreX 等异构加速器的统一服务栈
- 基于 TTFT 与输出速度等实时指标的质量感知动态限流
- Prefill/Decode 分离与统一 L3 KV cache 池架构
- 服务 Pod 故障时中断点续传生成中的请求

## 适用场景

- 在 Kubernetes 集群上部署和管理多个 LLM 服务
- 混合使用 GPU 与昇腾等异构加速器承载推理负载
- 按 SLO 目标自动扩缩容推理副本
- 通过 GUI 控制台管理模型部署与用户身份

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: ModelSphere is an open-source LLM inference platform designed to make production-grade model serving simple, effici
> L23: - **Broad Heterogeneous Accelerator Support.** Provides a unified serving stack across NVIDIA GPUs, Huawei Ascend, 

## 星数曲线

```mermaid
xychart-beta
    title "modelsphere/modelsphere 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 146 --> 746
    line [196, 197, 199, 275, 328, 372, 393, 409, 430, 454, 459, 506, 527, 582, 604, 630, 636, 654, 674, 675, 696, 695, 694]
```

2026-11-25 196 → 2026-12-24 694（+498）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4fe81d4d9669` · [字段定义](../../DATASET.md)*
