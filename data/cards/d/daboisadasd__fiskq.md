# daboisadasd/fiskq

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/daboisadasd/fiskq) · [官网](https://huggingface.co/0xref/Qwen4-35B-A3B-FiskQ-GGUF) · 个人维护

**单消费级 GPU 的 LLM GGUF 量化引擎与模型工厂**

面向本地/单卡环境提供模型量化流水线：测量各张量的 KL 敏感度，通过动态规划背包算法在标准 GGML 格式间分配位宽以命中目标显存预算，再经通道平滑、Hessian 坐标下降与全词表 KL 恢复微调量化参数。产物为 100% 标准 GGUF，可直接在 llama.cpp/Ollama/vLLM 等运行时加载。量化构建当前仅支持 NVIDIA CUDA（sm_80–sm_120），新模型家族需按架构编写适配器；多 GPU 路径作者声明未经实体机端到端验证。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段引擎：KL-Fisher 背包位宽分配 + 通道平滑/CD-VP + 全词表 KL 恢复
- 输出 100% 标准 GGML 格式（Q8_0 至 IQ1_M、MXFP4、NVFP4），无自定义格式或运行时 fork
- 单消费级 GPU（16+ GB VRAM）可量化 95B 级模型，溢出权重自动卸载到主机内存
- 提供多个预构建 GGUF 发布及 KL/推理基准数据

## 适用场景

- 在单张消费级显卡上为本地推理制作指定显存预算的 GGUF 量化
- 为 MoE/新架构模型生成可直装 llama.cpp 的量化版本
- 按 KL 曲线与基准结果挑选适合本地显存的量化档位

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # FiskQ — Open-Source Single-GPU Stock-GGUF Quantization
> L5: Every quant produced by FiskQ uses **100% standard GGML block formats** (`Q8_0` through `IQ1_M`, `MXFP4`, and native
> L21: FiskQ runs on a single consumer GPU (16+ GB VRAM) or single Colab GPU using leak-free public corpora, custom header

## 星数曲线

```mermaid
xychart-beta
    title "daboisadasd/fiskq 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d1064c7f547d` · [字段定义](../../DATASET.md)*
