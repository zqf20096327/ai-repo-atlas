# RobTand/prismaquant

⭐ 108 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**面向 LLM 的混合精度量化工具：在未分叉 vLLM 上原生服务压缩权重**

PrismaQuant 提供 LLM 混合精度量化流程，以 PACT v2 速率-失真分配在 FP4、FP8 与 BF16 之间为每个 Linear 与 MoE 栈选择格式与码率，替代人工逐层精度启发式。输出 compressed-tensors 容器在未分叉 vLLM 上原生服务，另提供 PQX/UTQ trellis 通道（尚未接入 main 导出注册表）与 Tessera 前代通道。求解由 Rust 引擎 pact-solve-rs 完成，发布前以 held-out 完整词表 vLLM KL 验证。提供 Rust 求解/I/O 引擎与 Bazel/BuildBuddy CI；GGUF 容器已弃用。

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

- PACT v2 五阶段 fail-closed 流程做全局精度分配（格式/码率/激活契约）
- 输出 compressed-tensors 容器在未分叉 vLLM 上原生运行 NVFP4/FP8/BF16
- Rust 求解器 pact-solve-rs 基于精确整数字节数与实时 VRAM 普查求解
- 25 个已发布模型覆盖 Qwen/LFM/GLM/DeepSeek 等架构 profile

## 适用场景

- 将大模型量化为 FP8/NVFP4/BF16 混合精度并在 vLLM 上直接服务
- 在显存受限环境下为 MoE 模型做逐栈精度预算分配
- 为支持的模型架构生成可在未分叉 vLLM 加载的量化工件

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization (PQ) with PACT v2 rate-distortion allocation — serving `compressed-tensors` nativ
> L60: Mixed-precision quantization has two orthogonal parts: **local rounding** (given a fixed format, how to encode one 
> L79: |**`compressed-tensors`**|Production (`main`)|Stock unforked vLLM (`--quantization compressed-tensors`)|Native `NVF

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-12-10 105 → 2026-12-23 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c822a069386c` · [字段定义](../../DATASET.md)*
