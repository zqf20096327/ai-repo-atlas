# ModelCloud/GPTQModel

⭐ 1,298 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**LLM 量化压缩工具包，支持多硬件后端推理部署**

将校准、量化、评估、转换与加速推理整合为单一工作流：从预训练模型出发，选择压缩方案（GPTQ、AWQ、QQQ、EXL3、Paro、MACaQ、NVFP4 等多种量化方法），验证质量后保存检查点，供原生推理或兼容部署引擎使用。以 PyPI 包形式发布，支持 NVIDIA CUDA、AMD ROCm/HIP、Intel XPU、Tenstorrent、Apple Metal/MLX 等硬件路径，并可导出 GGUF（需 llama-cpp-python extra）。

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

- 整合校准、量化、评估、转换与加速推理的统一工作流
- 支持 GPTQ/AWQ/QQQ/EXL3/MACaQ/NVFP4 等多种量化方法
- 覆盖 CUDA、ROCm、XPU、Tenstorrent、Metal/MLX 等硬件后端
- model.budget() 可估算上下文长度与批量大小是否适配显存预算

## 适用场景

- 将本地大模型压缩到低比特以减少显存占用
- 为 vLLM/SGLang 等部署引擎生成兼容检查点
- 在 AMD、Apple、华为等非 NVIDIA 硬件上运行量化模型
- 对比不同量化方法在 WikiText-2 困惑度上的质量表现

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L74: GPT-QModel brings calibration, quantization, evaluation, conversion, and accelerated
> L83: |**GPTQ**|Calibration-driven, low-bit weight quantization with mixed precision and broad checkpoint/runtime support

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 18 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-02"]
    y-axis "stars" 1275 --> 1300
    line [1281, 1283, 1284, 1277, 1288, 1289, 1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1298]
```

2026-10-30 1,281 → 2026-12-02 1,298（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `79be27623c5d` · [字段定义](../../DATASET.md)*
