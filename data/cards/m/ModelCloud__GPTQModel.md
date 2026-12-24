# ModelCloud/GPTQModel

⭐ 1,322 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多种硬件加速推理**

可扩展的 LLM 量化平台，支持压缩、评估与运行模型。提供 GPTQ、AWQ、EXL3、QQQ 等多种量化格式与 NF4/NF28/FTQ 等新型格式，支持 GGUF 检查点加载与打包为单文件 llama.cpp 运行时容器，7.15.0 起可在不安装 Transformers 的情况下独立运行 PyTorch 推理。通过 pip 安装，兼容 Transformers、vLLM、SGLang 等运行时， Transformers 为测试依赖而非运行时必需。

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

- 支持多种量化方法：GPTQ、AWQ、EXL3、QQQ、SINQ、NVFP4、LLVQ 等
- 支持 Nvidia CUDA、AMD ROCm、Apple Metal/MLX、Intel XPU、华为昇腾 NPU、Tenstorrent 加速
- package() API 可将量化检查点打包为单文件 GGUF 运行时容器
- gptqmodel doctor 命令检查环境，支持量化中断后按子集粒度恢复

## 适用场景

- 将大模型压缩到 2-8 bit 以降低显存占用
- 为 llama.cpp/vLLM/SGLang 准备量化推理检查点
- 在 Apple Silicon 或 AMD GPU 上运行量化模型推理
- 校准与评估量化后的模型困惑度

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L27: - **Model support** adds Qwen4 dense and MoE, including 35B-A3B, and Molmo3. `EngramConfig` quantizes Qwen4 MoE’s t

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b4c213d81440` · [字段定义](../../DATASET.md)*
