# ModelCloud/GPTQModel

⭐ 1,298 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**为 LLM 提供量化压缩、评估与多硬件加速推理的工具包**

GPTQModel 是一个 LLM 量化平台，把校准、量化、评估、格式转换与加速推理整合在一个工作流中：从预训练模型出发，选择压缩配方（GPTQ/AWQ/EXL3/GGUF/FP8/MACaQ 等十余种方法），验证质量后保存量化检查点，用于原生推理或兼容部署引擎。支持多GPU/加速器/CPU 后端与 MoE、多模态模型，通过 PyPI 发布，量化检查点可在 Hugging Face 检索。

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

- 十余种量化方法：GPTQ、ADMM-Q、AWQ、QQQ、EXL3、GGUF、FP8、MACaQ 等
- 覆盖 NVIDIA CUDA、AMD ROCm、Apple Metal/MLX、Tenstorrent 等后端
- 量化-评估-转换-推理一体化工作流，检查点可在兼容引擎部署
- 支持 dense 与 MoE 工作流，校准批次可自动调节

## 适用场景

- 把大模型压缩到低比特以减少显存占用后本地部署
- 为 GGUF/vLLM/SGLang 等引擎生成量化检查点
- 对比不同量化配方在 WikiText-2 等基准上的质量

## 场景标签

`模型量化` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L74: GPT-QModel brings calibration, quantization, evaluation, conversion, and accelerated
> L76: recipe, validate its quality, and save a checkpoint for native inference or a

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1275 --> 1300
    line [1281, 1283, 1284, 1277, 1288, 1289, 1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1298]
```

2026-10-29 1,281 → 2026-12-01 1,298（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b089f9cb940d` · [字段定义](../../DATASET.md)*
