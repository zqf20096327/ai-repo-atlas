# ModelCloud/GPTQModel

⭐ 1,322 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多硬件加速**

可扩展的 LLM 量化平台，提供模型压缩、校准、评估与打包运行能力。支持 GPTQ、AWQ、EXL3、NVFP4 等多种量化格式，可在 NVIDIA CUDA、AMD ROCm、Apple Metal/MLX、CPU 等后端执行打包推理；提供 checkpoint 恢复、`package()` 单文件运行时打包（含 llama.cpp GGUF 输出）、密钥值缓存压缩（SealKV）与连续解码。以 PyPI 包分发，Transformers 仅为测试依赖而非运行时必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种量化格式（GPTQ/AWQ/EXL3/NVFP4/2bit 格点量化等）与校准策略
- 支持 CUDA、ROCm、Metal/MLX、XPU、CPU 等多后端打包推理
- `package()` API 将量化 checkpoint 打包为单文件运行时容器，可输出 llama.cpp GGUF
- 量化任务支持中断后按子集粒度恢复，产出位一致 checkpoint

## 适用场景

- 把大模型量化到低比特以降低显存占用
- 将量化模型打包为 GGUF 供 llama.cpp 运行
- 在 AMD/Apple/NVIDIA 等不同硬件上执行量化模型推理
- 对量化前后的模型做困惑度等评估对比

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L43: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1294 --> 1324
    line [1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322]
```

2026-11-25 1,296 → 2026-12-24 1,322（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `626316958f65` · [字段定义](../../DATASET.md)*
