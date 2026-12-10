# dllm-labs/mojo-dllm

⭐ 615 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/dllm-labs/mojo-dllm) · [官网](https://dllm-labs.github.io/mojo-dllm/) · 组织维护

**用 Mojo 编写的扩散语言模型本地推理运行时**

以 Mojo 实现的本地推理二进制，从量化 GGUF 文件运行 LLaDA-8B、LLaDA-1.5、Dream-7B、Dream-Coder、DiffuCoder 等扩散语言模型；GGUF 读取、分词器、量化矩阵乘、GPU kernel 与去噪循环均为 Mojo，运行时不依赖 Python，GPU 可选。提供 CPU 与 NVIDIA GPU 两条路径、基准测试表（结果文件由 CI 校验）以及与 llama.cpp 的正确性对齐检查。要求 Linux x86-64、AVX2、glibc 2.34+，约 6 GB 空闲内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从量化 GGUF 运行 LLaDA/Dream/DiffuCoder 等扩散语言模型
- 运行时无 Python 依赖，GPU 路径为可选项
- CPU 与 NVIDIA GPU（int8 tensor core）双后端
- 基准表由 bench/results 结果文件渲染，CI 校验一致性

## 适用场景

- 在没有 GPU 的笔记本上本地运行扩散语言模型
- 对 LLaDA/Dream 模型做本地推理实验与基准对比
- 使用自有 GGUF 文件或 Hugging Face 仓库模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Local inference for diffusion language models, written in Mojo.
> L27: and the denoising loop are all Mojo. The `build/mojo-dllm` binary needs no

## 星数曲线

```mermaid
xychart-beta
    title "dllm-labs/mojo-dllm 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 540 --> 621
    line [546, 548, 571, 581, 584, 587, 588, 591, 597, 602, 606, 609, 611, 615]
```

2026-11-21 546 → 2026-12-10 615（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f1dd5eb2b3de` · [字段定义](../../DATASET.md)*
