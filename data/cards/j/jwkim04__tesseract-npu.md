# jwkim04/tesseract-npu

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jwkim04/tesseract-npu) · 个人维护

**开源全栈 FPGA NPU，加速 LLM 本地推理**

面向 LLM 推理的开源 NPU 全栈实现，分三部分：SystemVerilog 编写的 NPU 核（含片上 RISC-V 控制核）、C++20 固件运行时与内核 SDK（Tesseract Basis）、以及含 llama.cpp 与 PyTorch 后端的软件栈。实现在 AMD Alveo U200 FPGA 上运行 GGUF 模型，支持 full/matmul 两种执行模式与多 token 预测；无 FPGA 时可用 bit-exact 模拟器在 x86-64 Linux 上经 quickstart 脚本构建并对话。提供性能基准、性能剖析报告与调试工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NPU 核+固件 SDK+软件栈三合一的全栈开源实现
- 无 FPGA 可用 bit-exact 模拟器运行整个栈并聊天
- llama.cpp 直接运行 GGUF 模型，支持 MoE 与多 token 预测
- 提供 tsr-selftest/klcheck/tsr-prof/tsr-top 等验证与调试工具

## 适用场景

- 在 Alveo U200 FPGA 上本地推理 GGUF 格式 LLM
- 没有硬件时用模拟器研究和验证 NPU 设计
- 为芯片开发自定义 C++20 内核并在控制核上运行
- 分析每个 decode token 的周期分布与设备计数器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: A full-stack, open-source NPU for LLM inference.
> L14: - Software: llama.cpp and PyTorch backends, the Tesseract Pivot graph scheduler, bit-exact simulator, verification 
> L16: Runs GGUF models as shipped through llama.cpp with `-ngl`. Implemented on an AMD Alveo U200 FPGA. The U200 card hol

## 星数曲线

```mermaid
xychart-beta
    title "jwkim04/tesseract-npu 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-22"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-11-23 25 → 2026-12-22 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `951f43f8fa1f` · [字段定义](../../DATASET.md)*
