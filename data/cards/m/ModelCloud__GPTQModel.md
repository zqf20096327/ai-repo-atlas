# ModelCloud/GPTQModel

⭐ 1,313 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩与推理工具包**

GPT-QModel 是一个可扩展的 LLM 量化平台，提供压缩、校准、评估与推理能力，支持 GPTQ、AWQ、EXL3、NVFP4、QQQ 等多种量化方法，覆盖 249 种模型类型。可在 Nvidia CUDA、AMD ROCm、Intel XPU、Tenstorrent、华为昇腾 NPU 及 Intel/AMD/Apple CPU 上运行，并通过 HF Transformers、vLLM、SGLang 生态加载量化模型。提供 PyPI 发行与 `gptqmodel` 命令行工具，7.15.0 起支持独立 PyTorch 运行（无需安装 Transformers）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多种量化方法：GPTQ、AWQ、EXL3、NVFP4、SINQ、QQQ 等
- 覆盖 249 种模型类型，含独立 PyTorch 运行模式
- package() API 可将量化检查点打包为单文件运行时容器（含字节精确的 llama.cpp GGUF 输出）
- 支持 KV 缓存量化（SealKV、TurboQuant）与连续批处理推理

## 适用场景

- 把大模型压缩为低位宽检查点以降低显存占用
- 在不同硬件（CUDA/ROCm/XPU/NPU/CPU）上运行量化模型
- 对校准数据流式落盘以降低量化过程的内存需求
- 将量化检查点转换为 GGUF 格式供 llama.cpp 使用

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L1: GPT-QModel — LLM quantization

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1290 --> 1315
    line [1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313]
```

2026-11-18 1,292 → 2026-12-17 1,313（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2b3435596753` · [字段定义](../../DATASET.md)*
