# vllm-project/compressed-tensors

⭐ 344 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/vllm-project/compressed-tensors) · [官网](https://docs.vllm.ai/projects/compressed-tensors) · 组织维护

**面向 LLM 开发者与研究人员，统一存储多种压缩量化模型的张量格式库**

compressed-tensors 扩展 safetensors 格式，以统一可扩展的格式存储和管理压缩张量数据，覆盖 GPTQ、AWQ、SmoothQuant、SparseGPT、AutoRound 等压缩算法，支持 INT8、FP8、NVFP4、MXFP4 等数据类型。支持激活量化、混合精度、低比特/任意比特、KV cache 量化、非均匀分层方案、非结构化与 2:4 半结构化稀疏、旋转变换量化，并提供检查点格式转换与 CPU/磁盘/分布式模型卸载。设计上与 Hugging Face 模型、PyTorch、vLLM、SGLang 配合使用。以 Python 库形式提供，从 PyPI 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一检查点格式支持多种压缩方案（GPTQ/AWQ/SmoothQuant/SparseGPT 等）
- 支持非均匀量化：不同层可用不同量化方式
- 检查点转换（AutoAWQ、ModelOpt NVFP4、FP8 block 之间）
- CPU/磁盘/分布式透明模型卸载

## 适用场景

- 以统一格式存储和加载多种量化算法压缩后的模型
- 在推理引擎间切换压缩方案而不重写加载流程
- 将模型检查点在不同量化格式间转换
- 存储大于可用 VRAM 的模型并卸载到 CPU/磁盘

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: The `compressed-tensors` library extends the safetensors format, providing a versatile and efficient way to store an
> L9: `compressed-tensors` addresses this by providing a single, extensible format that can represent a wide variety of co
> L23: * **Open-Source Integration**: Designed to work seamlessly with Hugging Face models, PyTorch, vLLM, and SGLang.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/compressed-tensors 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 336 --> 346
    line [337, 339, 340, 341, 343, 342, 343, 344, 345, 344, 344]
```

2026-11-30 337 → 2026-12-29 344（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1176f5f371e0` · [字段定义](../../DATASET.md)*
