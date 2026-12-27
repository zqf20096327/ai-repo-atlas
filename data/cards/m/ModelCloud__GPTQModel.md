# ModelCloud/GPTQModel

⭐ 1,323 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，覆盖多硬件加速**

GPTQModel 是一个可扩展的 LLM 量化（压缩）平台，提供压缩、评估与运行模型的能力。支持 GPTQ、AWQ 等多种量化方法及 SINQ、NVFP4、LLVQ 等新增量化器，硬件覆盖 Nvidia CUDA、AMD ROCm、Intel XPU、Tenstorrent、华为昇腾 NPU 及 Intel/AMD/Apple CPU。通过 PyPI 分发，可与 Transformers/HF、vLLM、SGLang 配合使用；7.15 起支持不安装 Transformers 的独立 PyTorch 运行路径。README 以版本更新日志为主，安装细节在可见窗口之外。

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

- 多种量化器：GPTQ、AWQ、QQQ、SINQ、NVFP4、LLVQ、FTQ 等
- 硬件加速覆盖 CUDA、ROCm、XPU、Tenstorrent、昇腾 NPU、Metal
- package() API 可将量化检查点打包为单文件运行时容器（如 llama.cpp GGUF）
- 提供 gptqmodel doctor 环境检查等命令行工具

## 适用场景

- 把开源 LLM 压缩到 2-8 bit 以降低显存占用
- 在非 Nvidia 硬件（ROCm/昇腾/Apple silicon）上运行量化推理
- 为本地运行时打包生成 GGUF 检查点

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L26: - **Standalone PyTorch** now owns generation, continuous batching, paged KV caches, tokenizer and processor loading
> L33: - **Inference kernels** add a large-prefill cuBLAS path for eligible grouped AllSpark weights, extend fused GPTQ on

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1294 --> 1325
    line [1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1323, 1323]
```

2026-11-28 1,296 → 2026-12-27 1,323（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0bbfd4c6abee` · [字段定义](../../DATASET.md)*
