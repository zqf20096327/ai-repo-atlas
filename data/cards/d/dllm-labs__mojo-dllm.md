# dllm-labs/mojo-dllm

⭐ 606 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/dllm-labs/mojo-dllm) · [官网](https://dllm-labs.github.io/mojo-dllm/) · 组织维护

**用 Mojo 编写的扩散语言模型本地推理运行时**

从量化 GGUF 文件本地运行 LLaDA、Dream、DiffuCoder 等扩散语言模型，推理栈（GGUF 读取、分词器、量化矩阵乘、GPU kernel、去噪循环）以 Mojo 实现，运行时二进制不依赖 Python。支持 CPU 与 NVIDIA GPU 两种设备路径，提供 `run`/`setup`/`doctor`/`inspect` 等命令，并附带与 llama.cpp、diffuse-cpp 对比的基准结果及正确性校验流程。要求 Linux x86-64、AVX2 与约 6 GB 内存，GPU 路径需 compute capability 8.0 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 以 Mojo 实现完整推理栈，运行时二进制无需 Python
- 读取量化 GGUF 文件（Q4_K/Q6_K 投影矩阵），支持从 Hugging Face 仓库拉取模型
- CPU 与 NVIDIA GPU（int8 tensor core）两种设备路径
- 提供基准表与对 llama.cpp 的 logits/token 级一致性校验

## 适用场景

- 在本地机器上离线运行扩散语言模型生成文本
- 在没有 GPU 的 CPU 环境下推理 LLaDA/Dream 模型
- 为扩散 LM 推理实现做正确性与性能对照

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Local inference for diffusion language models, written in Mojo.
> L27: and the denoising loop are all Mojo. The `build/mojo-dllm` binary needs no
> L137: free memory. `run` picks an NVIDIA GPU with compute capability 8.0 or newer

## 星数曲线

```mermaid
xychart-beta
    title "dllm-labs/mojo-dllm 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 540 --> 612
    line [546, 548, 571, 581, 584, 587, 588, 591, 597, 602, 606]
```

2026-11-21 546 → 2026-12-05 606（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2bff83571ec4` · [字段定义](../../DATASET.md)*
