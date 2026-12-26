# RobTand/prismaquant

⭐ 108 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**混合精度 LLM 量化工具链：为模型分配 FP4/FP8/BF16**

PrismaQuant 提供 LLM 混合精度量化流程，用 PACT v2 速率-失真分配替代逐层手工精度启发式：以生产渲染 KL 敏感度探针、精确线字节与 GPU 常驻内存普查为约束，由 Rust 求解器 pact-solve-rs 做多约束优化，发布前经 held-out vLLM KL 门控。输出 compressed-tensors 容器可在未分叉 vLLM 上原生服务，另含 PQX/UTQ trellis 格式通道。提供 vLLM 插件、Rust 引擎与 Bazel CI，面向需要量化服务大模型的开发者。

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

- PACT v2 五阶段混合精度分配，Rust 求解器 pact-solve-rs 做精确多约束优化
- compressed-tensors 容器在未分叉 vLLM 上原生服务 NVFP4/FP8/BF16
- PQX/UTQ trellis 格式经 vllm-pqx 插件支持 CUDA 与 ROCm，14 档速率
- Hugging Face 已发布 25 个量化模型，含 Qwen/Gemma/DeepSeek 等架构 profile

## 适用场景

- 把自有大模型量化为混合精度后在 vLLM 上部署服务
- 在显存受限设备上按平台层级选择 W4A4/W8A8/W16A16 格式组合
- 查找已发布的 Qwen/MoE 等架构量化检查点直接使用

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization (PQ) with PACT v2 rate-distortion allocation — serving `compressed-tensors` nativ
> L38: **PQX** (`--quantization pqx`) is PrismaQuant's unrotated trellis wire container (`pqx-1.0`) and out-of-tree vLLM p
> L60: Mixed-precision quantization has two orthogonal parts: **local rounding** (given a fixed format, how to encode one 

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-26"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-12-10 105 → 2026-12-26 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `083a3ab2a818` · [字段定义](../../DATASET.md)*
