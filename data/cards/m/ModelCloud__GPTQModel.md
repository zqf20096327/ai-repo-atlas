# ModelCloud/GPTQModel

⭐ 1,311 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向 GPU/NPU/CPU 的 LLM 量化压缩与推理工具包**

GPTQModel 是一个可扩展的 LLM 量化平台，提供模型压缩、评估与推理能力，覆盖 Nvidia CUDA、AMD ROCm、Intel XPU、Tenstorrent、华为昇腾 NPU 及 Intel/AMD/Apple CPU，并可通过 HF、vLLM、SGLang 运行。支持多种量化方法（GPTQ、AWQ、EXL3、NVFP4、SINQ 等）、校准数据管理（DataShoal）、KV-cache 压缩（SealKV）、断点续跑，以及将量化检查点打包为 GGUF 单文件容器。以 PyPI 包形式发布，带 gptqmodel 命令行工具。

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

- 支持 GPTQ/AWQ/EXL3/NVFP4/SINQ 等多种量化方法
- 覆盖 CUDA、ROCm、XPU、昇腾 NPU 与多平台 CPU
- package() API 可将量化检查点打包为 llama.cpp 格式 GGUF 文件
- 校准支持磁盘溢写、断点续跑与自动批量大小

## 适用场景

- 在显存受限的设备上压缩并部署大语言模型
- 将 FP8 检查点转换为 4-bit 量化格式
- 为不同硬件后端（NVIDIA/AMD/华为 NPU）准备量化模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L43: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru
> L48: - **JIT kernel builds:** If `sccache` is on PATH it must be **0.18.0 or later**: older sccache breaks CUDA 13.3+ ke

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1289 --> 1313
    line [1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311]
```

2026-11-17 1,291 → 2026-12-16 1,311（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `97aca3d1ffd8` · [字段定义](../../DATASET.md)*
