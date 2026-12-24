# gpustack/gpustack

⭐ 6,286 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gpustack/gpustack) · [官网](https://gpustack.ai) · 组织维护 · 中文 README

**面向 AI 推理服务的开源 GPU 集群管理器**

GPUStack 是开源 GPU 集群管理器，用于 AI 模型服务与 GPU 实例供给：编排 vLLM、SGLang、TensorRT-LLM 等推理引擎，跨本地服务器、Kubernetes 与云管理 GPU 集群，支持 GPU 切片、prefill/decode 分离、共享 KV cache、投机解码及 Auto Tune 基准调优；可按需启动 SSH 可访问的 GPU 实例。面向开发团队、IT 组织与服务提供商提供 Model-as-a-Service，内置认证、访问控制、监控与 token 计量，通过 OpenAI 兼容 API 提供 LLM、语音、图像、视频模型服务。Worker 节点仅支持 Linux，服务器可运行于 CPU 节点。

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

- 多集群 GPU 管理：本地、Kubernetes、云，支持 GPU 切片与 VRAM/算力分配
- 可插拔推理引擎：自动配置 vLLM/SGLang/TensorRT-LLM，可接入自定义引擎
- 内置 Auto Tune 基准测试，按 SLO 探索峰值吞吐与最高并发
- 提供 OpenAI 兼容 API 端点与 Playground 聊天界面

## 适用场景

- 为团队搭建 Model-as-a-Service 平台统一提供模型 API
- 跨本地与云环境集中管理多个 GPU 集群与模型部署
- 按需启动 SSH GPU 实例进行开发与微调
- 用 Auto Tune 做吞吐压测与容量规划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: GPUStack is an open-source GPU cluster manager for AI model serving and GPU instance provisioning. It configures an
> L30: GPUStack enables development teams, IT organizations, and service providers to deliver Model-as-a-Service at scale.
> L21: - **Pluggable Inference Engines.** Automatically configures high-performance inference engines such as vLLM, SGLang

## 星数曲线

```mermaid
xychart-beta
    title "gpustack/gpustack 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6089 --> 6299
    line [6106, 6117, 6121, 6127, 6134, 6136, 6144, 6155, 6159, 6169, 6172, 6175, 6185, 6207, 6213, 6217, 6218, 6223, 6234, 6235, 6246, 6251, 6258, 6260, 6268, 6278, 6282]
```

2026-11-25 6,106 → 2026-12-24 6,282（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `388a18623d2b` · [字段定义](../../DATASET.md)*
