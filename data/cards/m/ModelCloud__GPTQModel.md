# ModelCloud/GPTQModel

⭐ 1,298 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多硬件加速**

GPTQModel 是一个可扩展的 LLM 量化平台，提供压缩、评估与运行量化模型的工具链，覆盖 CUDA GPU、ROCm、Intel XPU、Tenstorrent、华为昇腾 NPU 及多种 CPU 路径。核心机制包括多种量化器（GPTQ、AWQ、EXL3、QQQ、SINQ 等）、校准配置（spill_path 磁盘流式、attention sink 排除）、断点续跑与分层保存的检查点，以及通过 GPTQModel.load 的 placement 参数控制权重放置。7.x 起移除 Accelerate，改用自带 WeightLoader，并拒绝仅 pickle 格式检查点。以 PyPI 包分发，含 gptqmodel 命令行 doctor 环境检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种量化方法：GPTQ/AWQ/EXL3/QQQ/SINQ/TWLA/NVFP4 等
- 跨硬件推理后端：CUDA、ROCm、Metal/Apple silicon、Tenstorrent TTNN
- package() API 将量化检查点打包为单文件运行时容器（GGUF 等格式）
- 量化任务支持子集粒度断点续跑，恢复校验 packed tensor schema

## 适用场景

- 把大模型量化为低比特检查点以降低显存占用
- 在 AMD ROCm 或 Apple silicon 上运行量化模型推理
- 量化中断后从检查点恢复继续训练/压缩流程
- 将量化检查点打包为 GGUF 供 llama.cpp 使用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L26: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru
> L66: - **Tenstorrent:** Packed GPTQ inference through Torch/XLA and TTNN, multi-card execution, and block-float quantiza

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-04"]
    y-axis "stars" 1275 --> 1300
    line [1283, 1284, 1277, 1288, 1289, 1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1298]
```

2026-11-01 1,283 → 2026-12-04 1,298（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fb04a36574da` · [字段定义](../../DATASET.md)*
