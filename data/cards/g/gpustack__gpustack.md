# gpustack/gpustack

⭐ 6,268 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/gpustack/gpustack) · [官网](https://gpustack.ai) · 组织维护 · 中文 README

**面向 AI 模型服务的开源 GPU 集群管理平台**

GPUStack 是一个开源 GPU 集群管理器，用于编排 vLLM、SGLang、TensorRT-LLM 等推理引擎进行模型服务，并支持按需启动可通过 SSH 访问的 GPU 实例。功能覆盖跨本地服务器、Kubernetes 与云环境的多集群 GPU 管理、GPU 切分、可插拔推理引擎配置、prefill/decode 分离、共享 KV cache、投机解码（EAGLE3/MTP/N-grams）、内置基准测试（Auto Tune）、故障恢复、负载均衡、监控与访问控制。通过 Docker 部署 server 与 worker 节点，worker 仅支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨本地/Kubernetes/云的多集群 GPU 管理与 GPU 切分
- 自动配置 vLLM、SGLang、TensorRT-LLM 等可插拔推理引擎
- 内置 Auto Tune 基准测试寻找满足 SLO 的峰值吞吐
- 提供 OpenAI 兼容 API 端点与 API key 管理

## 适用场景

- 企业内部搭建 Model-as-a-Service 模型服务平台
- 统一管理多个 GPU 集群上的模型部署与资源分配
- 按需开 GPU 实例做开发与微调
- 对模型服务做吞吐/时延基准测试与容量规划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: GPUStack is an open-source GPU cluster manager for AI model serving and GPU instance provisioning. It configures an
> L30: GPUStack enables development teams, IT organizations, and service providers to deliver Model-as-a-Service at scale.
> L167: 4. You can now use the API key to access the OpenAI-compatible API endpoints provided by GPUStack. For example, us

## 星数曲线

```mermaid
xychart-beta
    title "gpustack/gpustack 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6085 --> 6284
    line [6101, 6106, 6117, 6121, 6127, 6134, 6136, 6144, 6155, 6159, 6169, 6172, 6175, 6185, 6207, 6213, 6217, 6218, 6223, 6234, 6235, 6246, 6251, 6258, 6260, 6268]
```

2026-11-23 6,101 → 2026-12-22 6,268（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8562881d0ee0` · [字段定义](../../DATASET.md)*
