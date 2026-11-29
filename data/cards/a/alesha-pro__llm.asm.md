# alesha-pro/llm.asm

⭐ 2,855 · Assembly · MIT · 推送 2026-11-28 · [GitHub](https://github.com/alesha-pro/llm.asm) · 个人维护

**纯 x86-64 汇编实现的 Qwen3-0.6B 推理、裸机 OS 与 Mini-GPT 训练器**

包含三个完整的 LLM 汇编工程：以纯 NASM 汇编（零 C、零 libc、零依赖）实现 Qwen3-0.6B 的 Linux 用户态推理（14.7 KB 二进制，BPE 分词器、GQA+RoPE+SwiGLU、多轮 KV-cache chat）、可直接引导的裸机 Qwen3-0.6B OS（VGA+PS/2 交互）以及从零实现的 FP32 Mini-GPT 训练器（解析式反向传播、AdamW、实时 Braille TUI）。需 x86-64 CPU 支持 AVX2+FMA+F16C，构建仅需 nasm 与 binutils；权重导出需一次性使用 python3。另含 Ring -1 hypervisor 与 eBPF 两个附属工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 纯 x86-64 NASM 汇编，零 C、零 libc、零运行时依赖
- 14.7 KB 静态 ELF 运行 Qwen3-0.6B（Q8_0），支持 --chat 多轮 KV-cache REPL
- 可引导的裸机 OS：Multiboot→Long Mode→AVX2/FMA/F16C→ACPI/APIC SMP→VGA 交互
- 从零 Mini-GPT 训练器：解析式反向传播、AdamW、实时 80x24 Braille TUI

## 适用场景

- 在无任何运行时依赖的 Linux 环境下运行 Qwen3-0.6B 推理
- 通过可引导 ISO 在 QEMU/Proxmox VE 或裸机上直接启动 LLM 聊天 OS
- 从零训练一个小型 GPT 并观察实时训练曲线
- 研究纯汇编实现的 transformer 数学内核与 SIMD GEMM

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: **Three complete LLM projects written in 100% pure x86-64 NASM assembly.**
> L12: |**01-qwen3-inference/**|`build/asm-llm`|**14,712 B** *(14,008 B `FAST_Q8=0`)*|**0**|Pure x86-64 NASM static Linux 

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/llm.asm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 0 --> 3124
    line [159, 1455, 2147, 2855]
```

2026-11-26 159 → 2026-11-29 2,855（+2,696）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a41c5fa86b56` · [字段定义](../../DATASET.md)*
