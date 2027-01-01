# nagisanzenin/nagi-quant

⭐ 60 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/nagisanzenin/nagi-quant) · [官网](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF) · 个人维护

**面向 llama.cpp 的 2-bit GGUF 量化编译器，附 Lean 4 形式化证明**

该仓库发布 Nagi-CDQ 量化编译器：以位精确方式生成 2-bit GGUF 权重，可直接在未修改的 stock llama.cpp 中运行，并输出实验套件（E01–E18c）、负结果记录与 14 条经验边界法则。仓库同时提供 13 个纯 Lean 4.37.1 模块（0 依赖 Mathlib，0 sorry）与 verify_all.sh 校验脚本。许可 Apache-2.0，作者个人维护。README 未给出编译器本身的安装命令，基准均在 H100 GPU 上执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nagi-CDQ 编译器在未修改的 stock llama.cpp 上生成 2-bit GGUF（零 C++ 改动、零自定义内核）
- 13 个自包含 Lean 4 证明模块，143 条编号定理/1,140 条声明，0 sorry
- 19 组实验套件（E01–E18c）包含负结果与 14 条经验边界法则
- 编译器带 pytest 测试（111/111 通过），支持 verify-logits 位精确对齐验证

## 适用场景

- 为 30B 级模型生成小于 10 GiB 的 2-bit GGUF 量化权重
- 在 stock llama.cpp 中直接部署量化模型并核对 logits 一致性
- 研究极端低位量化（IQ2 系列）的失败模式与理论依据

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L15: > **Why this repository is open:** Most extreme GGUF quantization pipelines ship only final weights without exposin
> L19: All benchmarks run identically on **unmodified stock `llama-server`** (`-ngl 99 -fa on --jinja`, greedy `temp=0.0`,

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nagi-quant 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 65
    line [5, 7, 8, 16, 45, 60]
```

2026-12-26 5 → 2027-01-01 60（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ae36c29a51fe` · [字段定义](../../DATASET.md)*
