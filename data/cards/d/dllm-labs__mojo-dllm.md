# dllm-labs/mojo-dllm

⭐ 631 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dllm-labs/mojo-dllm) · [官网](https://dllm-labs.github.io/mojo-dllm/) · 组织维护

**Mojo 编写的扩散语言模型本地推理运行时**

用 Mojo 实现的扩散语言模型（LLaDA、Dream 系列）本地推理运行时，从量化 GGUF 文件加载权重执行去噪生成；GGUF 读取、分词器、量化矩阵乘、GPU kernel 与去噪循环均为 Mojo 实现，运行时二进制不依赖 Python，GPU 为可选项。README 给出 CPU/GPU 基准表、与 llama.cpp 的逐步对比数据，并通过对 numpy、gguf 包与 llama.cpp 的 logits/token 一致性检查验证正确性。支持 Linux x86-64（AVX2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从量化 GGUF 运行 LLaDA-8B、LLaDA-1.5、Dream-7B、Dream-Coder、DiffuCoder 等模型
- CPU 与 NVIDIA GPU（--device gpu，int8 tensor cores）双路径，GPU 可选
- 二进制运行时无需 Python，附 --visual 逐步去噪可视化
- README 基准表由 bench/results 结果文件渲染，CI 校验表格与数据一致

## 适用场景

- 在没有 GPU 的笔记本上本地运行扩散语言模型生成文本
- 对扩散 LM 的 CPU/GPU 推理性能做可复现的基准测量
- 复现 LLaDA/Dream 与 llama.cpp 的 logits 与 token 一致性验证

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Local inference for diffusion language models, written in Mojo.
> L21: mojo-dllm runs **LLaDA-8B-Instruct**, **LLaDA-1.5**, **Dream-v0-Instruct-7B**,
> L22: **Dream-Coder-v0-Instruct-7B** and **DiffuCoder-7B-cpGRPO** from quantized GGUF

## 星数曲线

```mermaid
xychart-beta
    title "dllm-labs/mojo-dllm 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 565 --> 637
    line [571, 581, 584, 587, 588, 591, 597, 602, 606, 609, 611, 615, 616, 617, 618, 620, 622, 624, 625, 626, 627, 628, 629, 631]
```

2026-11-26 571 → 2026-12-25 631（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `aa51b6000178` · [字段定义](../../DATASET.md)*
