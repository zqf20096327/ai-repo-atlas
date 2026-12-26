# ModelCloud/GPTQModel

⭐ 1,323 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**LLM 量化压缩工具包，支持多硬件加速与推理框架**

GPTQModel 是一个 LLM 量化平台，提供多种量化方法（GPTQ、AWQ、EXL3、NVFP4 等）、校准配置与检查点保存/恢复能力，可将量化模型打包为 GGUF 等格式。支持 NVIDIA CUDA、AMD ROCm/HIP、Apple Metal/MLX、Intel XPU 等硬件后端，并配套 Marlin、Humming 等推理内核。提供 gptqmodel 命令行工具、package() 打包 API 与 per-layer 断点续跑。Transformers 为测试依赖而非运行时依赖；部分新格式（如 per-layer 保存）尚不能被 SGLang 加载。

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

- 多种量化器与格式：GPTQ、AWQ、EXL3、NVFP4、SINQ、TWLA 等
- package() API 可将量化检查点打包为单文件 GGUF 运行时容器
- 支持 CUDA、ROCm、Metal/MLX、XPU、CPU 等多硬件后端
- 提供 gptqmodel 命令行与 doctor 环境检查工具

## 适用场景

- 将 LLM 压缩到低位宽以降低显存占用并加速推理
- 将量化模型导出打包为 GGUF 供 llama.cpp 等运行时使用
- 在 NVIDIA/AMD/Apple 等不同硬件上执行量化与推理

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L26: - **Standalone PyTorch** supports checkpoint conversion, packed inference, calibrated GPTQ, and continuous decoding

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1294 --> 1325
    line [1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1323]
```

2026-11-27 1,296 → 2026-12-26 1,323（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b0cae63db410` · [字段定义](../../DATASET.md)*
