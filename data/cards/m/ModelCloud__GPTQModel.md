# ModelCloud/GPTQModel

⭐ 1,328 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化（压缩）工具包**

GPTQModel 是一个可扩展的 LLM 量化平台，提供压缩、评估与运行三类能力：内置 GPTQ、AWQ、SignRound、OmniQuant、AQLM 等多种量化方法，支持将检查点导出为 GPTQ 等格式并转换为 GGUF；自带原生推理运行时，处理生成、连续批处理、分页 KV 缓存与聊天模板。支持通过 HF、vLLM、SGLang 加载量化模型，硬件覆盖 Nvidia CUDA、AMD ROCm、Intel XPU、Apple MLX/Metal 与 CPU。以 PyPI 包分发，可选安装 Optimum、PEFT 实现互操作。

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

- 内置 GPTQ/AWQ/AQLM 等多种量化方法，可输出 GGUF 转换
- 自研推理运行时支持连续批处理与分页 KV 缓存，可不依赖 Transformers 独立运行
- 硬件覆盖 CUDA、ROCm、XPU、MLX/Metal 与 CPU
- 可安装 Optimum 与 PEFT 实现 LoRA 互操作与任务评测

## 适用场景

- 把大模型量化到 4 bit 以下以降低显存占用
- 在不同 GPU/NPU/CPU 后端上加载运行量化检查点
- 对量化前后模型的 logits、KL 散度等指标做评测对比

## 场景标签

`模型量化` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L33: - **Standalone PyTorch.** Both packages dropped the Triton install extra. The standalone wheel also removed its Tri

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1294 --> 1331
    line [1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1323, 1327, 1328, 1328]
```

2026-12-03 1,298 → 2027-01-02 1,328（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a8ed99f22f9c` · [字段定义](../../DATASET.md)*
