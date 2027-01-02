# ModelCloud/GPTQModel

⭐ 1,327 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**LLM 量化压缩工具包，支持多硬件后端与多量化方法**

可扩展的 LLM 量化平台，提供模型压缩、评估与运行能力，覆盖 GPU、加速器与 CPU。支持 GPTQ 及多种量化方法（OmniQuant、AWQ、VPTQ、AQLM 等）生成/转换 checkpoint，内置原生推理运行时（生成、连续批处理、分页 KV cache、GGUF 转换），可脱离 Transformers 独立运行；通过 HF、vLLM、SGLang 集成，覆盖文本、视觉、语音等多类模型家族。以 PyPI 包分发，提供文档与量化指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多种量化方法生成 GPTQ checkpoint，并可校准 MoE 路由
- 内置原生运行时：生成、连续批处理、分页 KV cache、GGUF 转换
- 支持 Nvidia CUDA、AMD ROCm、Intel XPU、Tenstorrent、昇腾 NPU 及多平台 CPU
- 与 Hugging Face、Optimum、PEFT、vLLM、SGLang 集成

## 适用场景

- 把大模型量化压缩后在本地或多类硬件上运行
- 对量化前后模型做 logits/KL/RMSE 评估
- 转换与兼容旧格式 checkpoint 并导出标准布局

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L33: - **Standalone PyTorch.** Both packages dropped the Triton install extra. The standalone wheel also removed its Tri
> L34: - **External integrations.** Install Optimum and PEFT directly for LoRA interoperability and Evalution directly for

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `227276b0fcf7` · [字段定义](../../DATASET.md)*
