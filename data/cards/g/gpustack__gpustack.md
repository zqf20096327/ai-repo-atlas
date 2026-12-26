# gpustack/gpustack

⭐ 6,288 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/gpustack/gpustack) · [官网](https://gpustack.ai) · 组织维护 · 中文 README

**面向开发与 IT 团队的 GPU 集群管理与模型服务平台**

开源 GPU 集群管理器：编排 vLLM、SGLang、TensorRT-LLM 等推理引擎，跨本地服务器、Kubernetes 与云提供商管理 GPU 集群，支持 GPU 切分、显存与算力配额配置，并可按需启动 SSH 可访问的 GPU 实例。内置性能调优模式、prefill/decode 分离、投机解码（EAGLE3/MTP/N-grams）支持与 Auto Tune 基准测试，提供认证、访问控制、监控（Grafana/Prometheus）与故障自动恢复。通过 OpenAI 兼容 API 提供 LLM、语音、图像、视频模型服务，服务器可运行于无 GPU 的 CPU 节点，worker 节点仅支持 Linux。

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

- 多集群 GPU 管理，支持 GPU 切分与显存/算力配额
- 可插拔推理引擎：vLLM、SGLang、TensorRT-LLM 及自定义引擎
- 内置 Auto Tune 基准测试，按 SLO 探索峰值吞吐/并发
- 支持 11 类加速器（NVIDIA/AMD/Ascend/海光/寒武纪等）

## 适用场景

- 在企业内部搭建 Model-as-a-Service 平台统一管理模型部署
- 跨本地与云环境调度 GPU 集群并按需开 GPU 实例
- 对部署做并发/吞吐基准测试与容量规划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: GPUStack is an open-source GPU cluster manager for AI model serving and GPU instance provisioning. It configures an
> L21: - **Pluggable Inference Engines.** Automatically configures high-performance inference engines such as vLLM, SGLang
> L30: GPUStack enables development teams, IT organizations, and service providers to deliver Model-as-a-Service at scale.

## 星数曲线

```mermaid
xychart-beta
    title "gpustack/gpustack 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6105 --> 6304
    line [6121, 6127, 6134, 6136, 6144, 6155, 6159, 6169, 6172, 6175, 6185, 6207, 6213, 6217, 6218, 6223, 6234, 6235, 6246, 6251, 6258, 6260, 6268, 6278, 6282, 6286, 6288]
```

2026-11-27 6,121 → 2026-12-26 6,288（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `42c8213d4d8c` · [字段定义](../../DATASET.md)*
