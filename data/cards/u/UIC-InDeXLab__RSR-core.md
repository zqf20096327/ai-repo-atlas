# UIC-InDeXLab/RSR-core

⭐ 10 · Python · MIT · 推送 2026-08-10 · [GitHub](https://github.com/UIC-InDeXLab/RSR-core) · 组织维护

**低比特矩阵向量乘法推理引擎，加速量化 LLM 解码**

RSR-core 实现针对低比特量化矩阵的矩阵向量乘法（matvec）内核：通过分组重复列模式、一次性聚合输入值再散射到输出行来执行计算，提供 CPU（C/AVX2/OpenMP）与 CUDA 两类后端。集成 HuggingFace 模型接口，需先运行预处理脚本转换权重并生成元数据，再运行文本生成；附内核级与端到端基准脚本及浏览器端 FastAPI+Vite 管理界面。安装需 Python ≥3.10 与 C 编译器，CUDA 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU（AVX2/OpenMP）与 CUDA 双后端低比特 matvec 内核（1-bit 与 1.58-bit）
- HuggingFace 模型预处理与推理流程（model_prep / model_infer）
- 内核级与端到端 LLM 基准脚本，含 best_k 自动搜索并输出 JSON
- FastAPI + Vite 浏览器界面管理预处理、推理与基准

## 适用场景

- 在 CPU 上运行 1.58-bit 量化 LLM 的本地推理
- 对量化 matvec 内核做基准测试与调参
- 预处理 HuggingFace 三值权重模型为 RSR 格式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: This repository contains the core kernels, model integrations, and benchmarking code for **RSR** across CPU and CUDA
> L7: This is especially useful for workloads such as low-bit LLM inference, where decoding repeatedly applies quantized m

## 星数曲线

```mermaid
xychart-beta
    title "UIC-InDeXLab/RSR-core 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `0215fb412db7` · [字段定义](../../DATASET.md)*
