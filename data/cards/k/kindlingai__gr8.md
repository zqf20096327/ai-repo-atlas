# kindlingai/gr8

⭐ 96 · Cuda · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kindlingai/gr8) · 组织维护

**在消费级硬件（DGX Spark）上本地运行大模型的 CUDA 推理引擎**

gr8 是一个从零用 CUDA 编写的推理引擎，面向 DGX Spark（GB10）与 RTX 5090 等设备，在 1–6 台机器上以张量并行服务 GLM-5.3、DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next、Inkling-2-Mini 等模型，首台机器提供 OpenAI 兼容 API；服务运行时不依赖 vLLM、PyTorch 或 NCCL。通过 Docker 镜像形式的 recipe 部署，用 `./gr8 switch` 秒级切换模型，并附带 Kindling dash 网页监控速度、KV cache 与集群节点。README 标注为 Beta 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从零编写的 CUDA 推理引擎，服务运行时不使用 vLLM、PyTorch 或 NCCL
- 在 1–6 台 DGX Spark (GB10) 上张量并行服务多个模型，提供 OpenAI 兼容 API
- recipe 以 Docker 镜像交付，`./gr8 switch` 实现模型秒级切换
- 混合精度 int4 KV cache（RoPE 键保持 BF16、Hadamard 旋转 INT4 等）

## 适用场景

- 在没有数据中心的 DGX Spark 集群上本地运行 GLM/DeepSeek 等模型
- 为本地模型提供 OpenAI 兼容 API 供应用调用
- 用 Kindling dash 监控集群上已加载模型的吞吐与 KV cache

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # gr8: a CUDA inference engine for DGX Spark
> L9: gr8 serves GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash, Qwen3.8-Flash-Next, Inkling-2-Mini, Qwen3-VL-Embedding and D
> L10: the model, see below), with an OpenAI-compatible API on the first box. gr8 is written from scratch in CUDA and uses

## 星数曲线

```mermaid
xychart-beta
    title "kindlingai/gr8 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-08"]
    y-axis "stars" 60 --> 98
    line [63, 69, 74, 81, 83, 85, 86, 87, 89, 90, 91, 93, 95, 95]
```

2026-11-08 63 → 2026-12-08 95（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e21d4bc29d89` · [字段定义](../../DATASET.md)*
