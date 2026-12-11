# ModelCloud/GPTQModel

⭐ 1,305 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多硬件加速**

可扩展的 LLM 量化平台，提供压缩、校准、评估与推理运行：支持 GPTQ/AWQ/EXL3/NVFP4/SINQ 等多种量化方法，提供校准数据管理（DataShoal）、断点续跑、KV-cache 压缩与连续解码。硬件覆盖 NVIDIA CUDA、AMD ROCm/HIP、Intel XPU、Tenstorrent、Apple Metal/MLX 及 CPU 路径。可通过 package API 将量化检查点打包为 GGUF 单文件运行时，模型加载走自有 WeightLoader（7.14 起）。以 PyPI 包形式分发，带 gptqmodel 命令行与 doctor 环境检查。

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

- 多种量化方法：GPTQ、AWQ、EXL3、NVFP4、SINQ、QQQ 等
- 量化检查点可打包为 llama.cpp GGUF 单文件运行时（package API）
- 支持 CUDA/ROCm/XPU/Tenstorrent/Metal/CPU 多后端推理
- 校准激活可流式落盘（spill_path）降低显存/内存占用

## 适用场景

- 在消费级或数据中心 GPU 上量化大模型为 4-bit 等低比特检查点
- 将量化模型打包为 GGUF 供 llama.cpp 生态推理
- 在 AMD/Intel/Apple/国产 NPU 等多硬件上运行量化模型
- 对量化前后模型做困惑度与漂移评估

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L40: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1288 --> 1306
    line [1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1305]
```

2026-11-12 1,290 → 2026-12-11 1,305（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `29e4385d3aa6` · [字段定义](../../DATASET.md)*
