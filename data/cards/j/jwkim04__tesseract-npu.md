# jwkim04/tesseract-npu

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jwkim04/tesseract-npu) · 个人维护

**面向开发者的开源 LLM 推理 NPU（FPGA 全栈实现）**

在 AMD Alveo U200 FPGA 上实现的全栈开源 NPU，用于运行 GGUF 大模型：Core 为 SystemVerilog 编写的 NPU 核（含 RISC-V 控制核），Basis 为 C++20 固件、内核库与 SDK，软件层提供 llama.cpp 与 PyTorch 后端、Pivot 图调度器、位精确模拟器与验证工具。通过 llama.cpp 的 -ngl 直接运行 GGUF 模型，支持 MoE、MTP 投机解码与 DFlash-2 drafter；整套栈可在无 FPGA 卡的位精确模拟器上运行（Linux x86-64）。README 给出多款模型的 prefill/decode 吞吐与每瓦数据。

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

- SystemVerilog NPU 核 + C++20 固件/SDK + llama.cpp、PyTorch 双后端的全栈开源实现
- 位精确模拟器：无需 FPGA 卡即可在 Linux x86-64 上试运行并生成逐 token 剖析报告
- 支持 MoE 路由算子、multi-token prediction 与独立 drafter 模型投机解码
- 附 tsr-selftest/klcheck/numcheck/tsr-prof/tsr-top/tsr-dbg 等验证、剖析与调试工具

## 适用场景

- 在 Alveo U200 上用 llama.cpp 加速运行 GGUF 大模型
- 没有 FPGA 卡时用模拟器体验 NPU 推理并分析 token 剖析报告
- 基于内核 SDK 与 PyTorch 后端开发自定义内核或接入自有模型
- 研究 NPU 微架构、图调度与软硬件协同设计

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
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-24"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-11-25 25 → 2026-12-24 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3f8900c5dbef` · [字段定义](../../DATASET.md)*
