# ModelCloud/GPTQModel

⭐ 1,308 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**给开发者做多后端硬件的 LLM 量化压缩工具包**

以 Python 库（PyPI）形式发布的 LLM 量化平台，覆盖压缩、评估与运行三个环节：支持 GPTQ、AWQ、EXL3、NVFP4、SINQ 等多种量化方法，提供校准数据集管理（DataShoal）、断点续跑、KV-cache 压缩（SealKV）、量化检查点打包为 GGUF 单文件等能力，并可在 CUDA、ROCm、XPU、Tenstorrent、NPU、CPU 及 Metal 等后端执行推理。支持 249 种模型类型的独立 PyTorch 路径，也可经 Transformers/HF 生态使用。量化运行涉及 JIT 内核编译，可通过编译器缓存控制。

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

- 多硬件后端支持：CUDA、ROCm、XPU、Tenstorrent、昇腾 NPU、Apple Metal 与 CPU
- 多种量化方法：GPTQ、AWQ、EXL3、NVFP4、QQQ、SINQ、MACaQ 等
- package() API 将量化检查点打包为 llama.cpp 兼容 GGUF 单文件
- 独立 PyTorch 路径覆盖 249 种模型类型，无需安装 Transformers

## 适用场景

- 将大模型量化为 4-bit 及更低精度以降低显存占用
- 在非 NVIDIA 硬件（AMD/Intel/华为 NPU/苹果芯片）上运行量化模型
- 把量化检查点转换为 GGUF 供 llama.cpp 使用
- 量化任务中断后从子集粒度恢复继续运行

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: GPT-QModel — LLM quantization
> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L50: - **Breaking: Accelerate removed.** Weights load through GPT-QModel's own `WeightLoader`. `GPTQModel.load` takes `p

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1289 --> 1309
    line [1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308]
```

2026-11-15 1,290 → 2026-12-14 1,308（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b58a54f2e3af` · [字段定义](../../DATASET.md)*
