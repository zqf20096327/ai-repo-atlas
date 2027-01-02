# KaneQuah/ComfyUI-P100-TensorParallel

⭐ 5 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/KaneQuah/ComfyUI-P100-TensorParallel) · 个人维护

**多张 Tesla P100 上张量并行运行 LTX-2.5/H3 视频模型的 ComfyUI 节点**

一组 ComfyUI 自定义节点，将 LTX-2.5 与 MiniMax H3 视频 DiT 按 attention 头和 FFN 列切分到多张 16GB Pascal 卡（Tesla P100，sm_60）上，每卡仅存并读取自身权重分片（GGUF Q8_0 或 fp8），配合多卡 VAE 解码与面向 Pascal 的 cuBLAS 16F attention/GEMM 路径补足缺失的 bf16 与 flash-attention 内核。README 给出 4 卡与 2 卡的端到端耗时数据、安装命令、示例工作流图和 CPU-only 测试。要求 Linux、NVIDIA GPU、支持相应模型的 ComfyUI 构建，可选内核需 nvcc 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LTX-2.5 与 MiniMax H3 按头/FFN 列张量并行，分片直接从 GGUF Q8_0 / fp8 读取
- 多卡 VAE 解码节点，输出与单卡解码逐位一致
- 面向 Pascal 的 cuBLAS COMPUTE_16F GEMM attention 与线性层
- 提供 4 卡/2 卡 API 格式示例工作流与 CPU-only 测试

## 适用场景

- 在多张 16GB Pascal 卡上运行 23.6GB 的 LTX-2.5 GGUF 模型
- 生成带音频的 LTX-2.5 图生视频/文生视频片段
- 通过多卡分摊 VAE 解码缩短生成时长

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI custom nodes that run the **LTX-2.5** and **MiniMax H3** video DiTs on several 16 GB Pascal cards at once
> L104: - **System:** Linux and NVIDIA GPUs. cuBLAS and the CUDA driver are reached through ctypes.
> L148: The graph order is: loader with a small GPU allocation → (LoRA) → tensor-parallel node → guider/sampler →

## 星数曲线

```mermaid
xychart-beta
    title "KaneQuah/ComfyUI-P100-TensorParallel 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8ebeab906845` · [字段定义](../../DATASET.md)*
