# gpustack/gpustack

⭐ 6,320 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gpustack/gpustack) · [官网](https://gpustack.ai) · 组织维护 · 中文 README

**面向团队的 GPU 集群管理平台：编排推理引擎并按需分配 GPU 实例**

开源 GPU 集群管理器，负责配置与编排 vLLM、SGLang、TensorRT-LLM 等推理引擎，并按需启动可 SSH 访问的 GPU 实例。功能覆盖跨本地/Kubernetes/云的多集群管理、GPU 切分与显存/算力分配、低延迟或高吞吐的预调优配置、prefill/decode 分离、共享 KV cache、投机解码（EAGLE3/MTP/N-grams）、内置 Auto Tune 基准调优，以及故障恢复、负载均衡、监控、认证与访问控制。服务器可运行于 CPU-only 节点，worker 节点仅支持 Linux。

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

- 可插拔推理引擎架构，自动配置 vLLM/SGLang/TensorRT-LLM，支持自定义引擎
- GPU 切分与按需 SSH GPU 实例，跨本地/K8s/云多集群管理
- 内置 Auto Tune 基准测试，按 SLO 探索峰值吞吐与最高并发
- 提供 OpenAI 兼容 API 端点与 token 用量计量

## 适用场景

- 为团队搭建 LLM/语音/图像/视频模型的 Model-as-a-Service 平台
- 统一管理本地与云上的多套 GPU 集群资源
- 部署前通过基准测试确定吞吐与容量规划
- 按需启动 GPU 实例用于开发、微调与交互式任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: GPUStack is an open-source GPU cluster manager for AI model serving and GPU instance provisioning. It configures an
> L30: GPUStack enables development teams, IT organizations, and service providers to deliver Model-as-a-Service at scale.

## 星数曲线

```mermaid
xychart-beta
    title "gpustack/gpustack 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6143 --> 6336
    line [6159, 6169, 6172, 6175, 6185, 6207, 6213, 6217, 6218, 6223, 6234, 6235, 6246, 6251, 6258, 6260, 6268, 6278, 6282, 6286, 6288, 6290, 6292, 6304, 6308, 6320, 6320]
```

2026-12-04 6,159 → 2027-01-02 6,320（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b4b22ccef174` · [字段定义](../../DATASET.md)*
