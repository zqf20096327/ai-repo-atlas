# ModelCloud/GPTQModel

⭐ 1,327 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向 LLM 的量化压缩工具包，支持多硬件加速与推理框架导出**

以 PyPI 包形式发布的 LLM 量化平台，提供 GPTQ、AWQ、SignRound、OmniQuant、VPTQ、AQLM 等多种量化方法，输出 GPTQ 或自有格式检查点，并支持检查点转换与 legacy 参数名映射。运行时覆盖 CUDA、ROCm、XPU、Tenstorrent、华为昇腾 NPU 及 Intel/AMD/Apple CPU，配合 HF Transformers、vLLM、SGLang 使用；8.0 版起提供不依赖 Transformers 的独立 PyTorch 运行时，支持生成、连续批处理与 GGUF 转换。面向需要对模型做压缩、评估与部署的开发者。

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

- 支持 GPTQ/AWQ/SignRound/OmniQuant/VPTQ/AQLM 等多种量化方法与格式
- 硬件覆盖 Nvidia CUDA、AMD ROCm、Intel XPU、昇腾 NPU 与 Apple MLX/Metal
- 配合 HF Transformers、vLLM、SGLang 使用，支持 GGUF 加载与转换
- 原生运行时提供连续批处理、paged KV cache 与模型评估

## 适用场景

- 将 LLM 量化到低比特以减小体积后部署到 GPU/NPU/CPU
- 为 vLLM/SGLang 推理准备量化检查点
- 用评估流程对比量化前后的模型质量

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L34: - **External integrations.** Install Optimum and PEFT directly for LoRA interoperability and Evalution directly for

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 1294 --> 1330
    line [1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1323, 1327]
```

2026-12-01 1,298 → 2026-12-31 1,327（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5cfb572dec9b` · [字段定义](../../DATASET.md)*
