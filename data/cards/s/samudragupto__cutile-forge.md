# samudragupto/cutile-forge

⭐ 3 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/samudragupto/cutile-forge) · [官网](https://github.com/samudragupto/cutile-forge#readme) · 个人维护

**单 GPU 研究推理平台：基于 CuTile DSL 的编译器与量化推理运行时**

构建在 NVIDIA CuTile Python DSL 上的 GPU 编译器与单 GPU 推理平台，面向 sm_120 Blackwell 硬件。核心机制包括 Tile-Fusion 图编译器（8→3 融合规则）、零 ATen 全步 CUDA-graph 解码运行时、覆盖 GPTQ/AWQ/GGUF/FP8 等 10+ 格式的原生量化内核、PCIe DMA 混合流式加载（单张 32 GB GPU 运行 70B 模型）、前缀缓存与分组 GQA 解码，并暴露 OpenAI 兼容的 FastAPI 服务层与 torch.compile 后端。README 明确标注多项 FAIL/UNVALIDATED 限制，多 GPU 运行时因硬件原因被搁置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 cuda.tile DSL 的 Tile-Fusion 图编译器与零 ATen CUDA-graph 运行时
- 原生量化内核覆盖 GPTQ、AWW、GGUF Q4_0~Q6_K、INT8、FP8 等 10+ 格式
- PCIe DMA 混合流式加载：单张 32 GB GPU 运行 Llama-2-70B-GPTQ
- OpenAI 兼容 FastAPI 服务层与 torch.compile(backend="cutile_forge") 零代码改动接入

## 适用场景

- 在单张消费级 GPU 上运行量化后的开源大模型推理服务
- 研究 GPU tile 级算子融合与 CUDA graph 捕获/重放
- 通过 OpenAI 兼容接口为应用提供本地模型服务

## 场景标签

`模型量化` `推理引擎` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L27: **CuTileForge (`v5.1.0`)** is a single-GPU research inference platform, GPU compiler, and ML systems stack built na
> L33: > **Phase 28 Single-GPU Production Platform (`v5.0.0`, RTX 5090 `sm_120` only · `v5.0.0` · `SINGLE_GPU_DEPLOYMENT.m
> L31: > **External Comparison (`Qwen/Qwen2.5-0.5B` FP16, Pinned `vLLM 0.34.0` & `SGLang 0.5.23`, Zero Pin Drift):** On id

## 星数曲线

```mermaid
xychart-beta
    title "samudragupto/cutile-forge 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `1fba04dce33d` · [字段定义](../../DATASET.md)*
