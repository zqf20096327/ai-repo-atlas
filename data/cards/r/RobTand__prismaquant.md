# RobTand/prismaquant

⭐ 108 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**LLM 混合精度量化工具：在 vLLM 上服务 FP4/FP8/BF16 混合模型**

面向 LLM 部署的混合精度量化项目，用 PACT v2 速率-失真分配替代人工逐层精度启发式：通过生产渲染的 KL-Fisher 敏感性探测、精确 wire 字节与显存统计，由 Rust 求解器 pact-solve-rs 做多约束优化，并以留出集上的 vLLM 全词表 KL 作为发布门槛。输出 compressed-tensors 格式可在未分叉的 vLLM 上原生服务，另提供 PQX/URTQ trellis 量化格式插件。支持 Qwen、GLM、DeepSeek 等架构 profile，在 Hugging Face 发布 25 个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PACT v2 五阶段 fail-closed 全局精度分配（pact-solve-rs 精确多约束求解）
- compressed-tensors 格式在未分叉 vLLM 上原生服务（NVFP4/FP8/BF16）
- PQX/URTQ trellis 量化 lane，覆盖 CUDA 与 ROCm，14 档码率
- Hugging Face 上 25 个已发布模型与交互式分配图（prismaquant.org）

## 适用场景

- 在显存受限设备上以混合精度部署 27B–295B 级 LLM
- 为 MoE 模型按层/专家自动分配 FP4/FP8/BF16 精度
- 在 Blackwell/Apple Silicon/AMD GPU 上做本地量化推理

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization (PQ) with PACT v2 rate-distortion allocation — serving `compressed-tensors` nativ
> L79: |**`compressed-tensors`**|Production (`main`)|Stock unforked vLLM (`--quantization compressed-tensors`)|Native `NVF

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-27"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-12-10 105 → 2026-12-27 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0dd81df6acd4` · [字段定义](../../DATASET.md)*
