# alesha-pro/llm.asm

⭐ 5,446 · Assembly · MIT · 推送 2026-12-03 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**纯 x86-64 汇编实现的 LLM 推理、裸机 OS 与训练器合集**

由多个子项目组成：纯 NASM 汇编实现的 Qwen3-0.6B 推理引擎（33.2 KB ELF）、可从 USB/UEFI 启动的裸机 OS（39.2 KB）、从零实现的 Mini-GPT 训练器（带 Braille TUI）、GPU 裸机引擎与 UEFI OS、Ring -1 hypervisor、eBPF LSM 等。通过 make 从源码构建，无需 libc 与运行时依赖；README 给出与 llama.cpp CPU 推理的多线程吞吐对比数据及 PyTorch 数值一致性验证。要求支持 AVX2+FMA+F16C 的 x86-64 CPU，可用 nasm 与 GNU binutils 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% x86-64 NASM 汇编实现，零 C、零 libc、零运行时依赖
- 含推理引擎、裸机可启动 OS、Mini-GPT 训练器等多个子项目
- 提供 FAST_Q8 INT8xINT8 AVX2+F16C 内核与并行 GQA
- README 附多线程吞吐基准与 PyTorch 数值一致性验证

## 适用场景

- 在无操作系统的裸机环境运行 Qwen3 模型推理
- 从零学习 Transformer 推理与训练的汇编级实现
- 构建极小体积、无依赖的 LLM 运行环境

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: |`00`|`00-engine/` · **Zero-Linux Bare-Metal GPU Engine & UEFI OS** (`Qwen3.6-35B-A3B` / `Qwen3.5-35B-A3B`)|**528 K
> L60: git clone https://github.com/alesha-pro/llm.asm.git && cd llm.asm
> L75: - **Requirements:** x86-64 CPU with **AVX2 + FMA + F16C** (Phases 1–2 also build for AVX + SSE4.1 only with `AVX1=1

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 5974
    line [159, 1455, 2147, 2855, 3649, 4275, 4703, 5446]
```

2026-11-26 159 → 2026-12-04 5,446（+5,287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `19553366da08` · [字段定义](../../DATASET.md)*
