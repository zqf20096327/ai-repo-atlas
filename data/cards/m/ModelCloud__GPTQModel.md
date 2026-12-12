# ModelCloud/GPTQModel

⭐ 1,306 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包**

GPTQModel 是一个 LLM 量化平台，提供压缩、评估与运行能力，覆盖多种 GPU、加速器与 CPU 后端。支持 GPTQ、AWQ、EXL3、NVFP4、QQQ 等多种量化方法与校准流程（含校准数据流盘、断点续跑），提供 package() API 将量化检查点打包为单文件运行时容器（含 llama.cpp GGUF 字节级写入），并支持 249 种模型类型的独立 PyTorch 推理路径。以 PyPI 包发布，通过 HF、vLLM、SGLang 生态配合使用。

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

- 多种量化方法（GPTQ/AWQ/EXL3/NVFP4/QQQ/FITQ 等）与校准配置 API
- package() API 将量化检查点打包为单文件运行时容器，目标格式含 llama.cpp GGUF
- 独立 PyTorch 路径支持 249 种模型类型，无需安装 Transformers
- 支持 CUDA、ROCm、XPU、Tenstorrent、昇腾 NPU 与 CPU 等后端

## 适用场景

- 将大语言模型量化为 2/4/8-bit 检查点以降低显存占用
- 在 Nvidia/AMD/Intel/华为等不同硬件上运行量化模型
- 对量化后的模型做困惑度评估与校准精度调优

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1288 --> 1307
    line [1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1306]
```

2026-11-13 1,289 → 2026-12-12 1,306（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fecb17bfa0f1` · [字段定义](../../DATASET.md)*
