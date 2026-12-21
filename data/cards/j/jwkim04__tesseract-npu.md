# jwkim04/tesseract-npu

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/jwkim04/tesseract-npu) · 个人维护

**开源全栈 FPGA NPU：在硬件上运行 LLM 推理**

面向 LLM 推理的开源全栈 NPU，分三层：SystemVerilog 编写的 NPU 核心（含片上 RISC-V 控制核）、C++20 固件/内核库/内核 SDK，以及含 llama.cpp 与 PyTorch 后端、图调度器、位精确模拟器和验证工具的软件栈。直接运行 llama.cpp 原样加载的 GGUF 模型，实现在 AMD Alveo U200 FPGA（32 GiB DDR4）；无硬件时整套栈可在 x86-64 Linux 模拟器上运行，quickstart 脚本一键构建并运行模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SystemVerilog NPU 核心 + C++20 固件 SDK + llama.cpp/PyTorch 后端的全栈实现
- 无需 FPGA 卡即可在位精确模拟器上运行整个栈
- 支持 GGUF 模型、MoE 路由、多 token 预测与 Gated DeltaNet 层
- tsr-selftest/klcheck/numcheck/tsr-prof/tsr-top 等自检、验证与剖析工具

## 适用场景

- 在 Alveo U200 FPGA 上做 LLM 推理加速
- 没有硬件时先在模拟器上体验和剖析推理过程
- 为 NPU 编写自定义内核并用 GDB 调试控制核

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: A full-stack, open-source NPU for LLM inference.
> L12: - Tesseract Core hardware: NPU core in SystemVerilog with an on-chip RISC-V control core.
> L14: - Software: llama.cpp and PyTorch backends, the Tesseract Pivot graph scheduler, bit-exact simulator, verification 

## 星数曲线

```mermaid
xychart-beta
    title "jwkim04/tesseract-npu 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-11-22 25 → 2026-12-21 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3f50647cee64` · [字段定义](../../DATASET.md)*
